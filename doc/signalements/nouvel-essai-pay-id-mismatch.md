# Paiement réussi au second essai sur la page de paiement : avis refusé (`pay_id_mismatch`), commande laissée « Échouée »

## Contexte

- Module Axepta Online pour WooCommerce **2.3.1**, WooCommerce 11.3.2, PHP 8.4
- Mode production, page de paiement en redirection (`REDIRECT`), capture automatique, carte (CB)

## Ce qui se passe

1. La cliente valide sa commande. Le module crée la transaction locale (`transId` = N) et la redirige vers la page de paiement Axepta (PayID **A**).
2. L'authentification 3-D Secure échoue (`AUTHENTICATION FAILED`, code `22940200`). La notification arrive, la commande passe « Échouée ».
3. Un peu plus d'une heure plus tard, la cliente réessaie sur la même page de paiement, restée ouverte. Le paiement réussit : AUTHENTICATE, AUTHORIZE puis CAPTURE dans le tableau de bord. Axepta a créé un **nouveau PayID B**, toujours avec le `transId` N et la même `refNr`.
4. Axepta envoie la notification pour B. Le module la refuse :
   ```
   WARNING [SECURITY] Webhook payment validation failed {"reason":"pay_id_mismatch","trans_id":"N"}
   ```
   Il répond pourtant HTTP 200 (`VALIDATION_FAILED`) : Axepta considère la notification comme livrée et ne la renvoie pas.
5. Résultat : l'argent est capturé chez Axepta, mais la commande reste « Échouée » dans WooCommerce. Aucune note sur la commande, aucune alerte au marchand.

## Attendu

Un nouvel essai réussi sur la page de paiement, pour la même transaction, le même montant et la même commande, valide la commande comme un premier essai réussi.

## Cause

`Axepta_BNPP_Helper::resolve_order_for_verified_payment()` (`helper/class-axepta-bnpp-helper.php`) compare le PayID de la notification au PayID enregistré sur la transaction locale :

```php
if (!empty($transaction->pay_id) && $api_pay_id !== ''
    && strcasecmp((string) $transaction->pay_id, $api_pay_id) !== 0) {
    $empty['error'] = 'pay_id_mismatch';
    return $empty;
}
```

Le PayID enregistré est celui du premier essai. Or la page de paiement crée un nouveau PayID à chaque essai, en gardant le `transId` : tout nouvel essai est donc refusé. Le même contrôle bloque aussi le retour de la cliente (`handle_api_return`), et dans ce cas sans aucune ligne de journal (seulement `wc_add_notice`).

## Correctif proposé

Accepter le nouveau PayID tant que la transaction locale n'est pas déjà réussie. Le contrôle reste sûr :
- le détail du paiement vient de l'API, interrogée avec ce PayID ; le premier contrôle (PayID de la réponse = PayID demandé) est conservé ;
- le marchand, le montant et la devise sont déjà vérifiés plus bas par `validate_payment_response_matches_order()` ;
- on ajoute une vérification de la référence de commande (`order.merchantReference`).

`update_transaction_from_api_response()` enregistre ensuite le nouveau PayID sur la transaction, si bien qu'un remboursement depuis WooCommerce vise le bon paiement.

```diff
--- a/helper/class-axepta-bnpp-helper.php
+++ b/helper/class-axepta-bnpp-helper.php
@@ public static function resolve_order_for_verified_payment(
         if (!empty($transaction->pay_id) && $api_pay_id !== ''
             && strcasecmp((string) $transaction->pay_id, $api_pay_id) !== 0) {
-            $empty['error'] = 'pay_id_mismatch';
-            return $empty;
+            // Nouvel essai sur la page de paiement : Axepta crée un nouveau PayID pour le même transId.
+            // Accepté si la transaction locale n'est pas déjà réussie ; le marchand, la commande,
+            // le montant et la devise sont vérifiés plus bas sur le détail renvoyé par l'API.
+            $stored_status = strtoupper((string) ($transaction->status ?? ''));
+            if ($stored_status === Axepta_BNPP_Constant::STATUS_SUCCESS) {
+                Axepta_Bnpp_Log::warning('[SECURITY] New PayID for an already successful transaction (possible double payment)', [
+                    'trans_id'      => $trans_id,
+                    'stored_pay_id' => (string) $transaction->pay_id,
+                    'pay_id'        => $api_pay_id,
+                ]);
+                $empty['error'] = 'pay_id_mismatch';
+                return $empty;
+            }
+            Axepta_Bnpp_Log::info('[RETRY] New PayID for transaction (new attempt on the payment page)', [
+                'trans_id'      => $trans_id,
+                'stored_pay_id' => (string) $transaction->pay_id,
+                'pay_id'        => $api_pay_id,
+            ]);
         }

         $transaction_order_id = (int) $transaction->order_id;
@@
         $order = wc_get_order($transaction_order_id);
         if (!$order) {
             $empty['error'] = 'order_not_found';
             return $empty;
         }
 
+        $merchant_reference = trim((string) ($api_response['order']['merchantReference'] ?? ''));
+        if ($merchant_reference !== '' && $merchant_reference !== (string) $order->get_id()) {
+            $empty['error'] = 'order_mismatch';
+            return $empty;
+        }
+
         $validation_error = self::validate_payment_response_matches_order($order, $api_response);
```

Compatible PHP 7.1.

## Pistes complémentaires

- **Retour de la cliente** : journaliser le refus dans `handle_api_return()`, comme pour la notification. Aujourd'hui, le refus n'y laisse aucune trace.
- **Note sur la commande** : quand une notification d'un paiement réussi est refusée, poser une note sur la commande. Le marchand ne voit aujourd'hui qu'une commande « Échouée », alors que le tableau de bord Axepta montre un paiement capturé.
- **Commande déjà payée par un autre moyen** (par exemple PayPal après une tentative par carte) : un paiement Axepta réussi qui arrive ensuite est ignoré (`is_actionable_for_webhook` / `is_order_already_processed`) avec un simple `info`. Un `warning` aiderait à repérer la double paie à rembourser.
