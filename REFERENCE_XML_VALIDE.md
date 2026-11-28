# Référence validée Chorus Pro — 28 novembre 2026

**Fichier de référence local (NE PAS publier : contient les justificatifs) :** `CHORUS_GROUPE_3_REQUISITIONS_MODELE_VALIDE.xml`.
**Confirmation utilisateur :** flux intégré dans Chorus Pro, 3 réquisitions GAV TJ Chalon-sur-Saône, total 172,50 €, 3 justificatifs PDF encapsulés individuellement dans des ZIP base64.

## Règle de maintenance
Ne JAMAIS reconstruire les blocs métier UBL par approximation. Comparer les sorties du générateur avec ce modèle accepté (et avec `ChorusPro_CHAOUCHE_V3_TEST(1).xml`, XML unitaire accepté). Vérifier l'ordre des balises, les valeurs et attributs, les totaux, les pièces jointes, le code d'autorité `OFFICIER_POL_JUD`, la référence client, les adresses, la fiscalité et le canal `IBAN`.

Le modèle validé contient notamment :
- `InvoicePeriod/Description` ; `OrderReference/CustomerReference` ; `ContractDocumentReference`
- `AccountingSupplierParty/Party/PartyTaxScheme` et `PartyLegalEntity`
- `AccountingCustomerParty/Party/PostalAddress` et `PartyTaxScheme`
- `Delivery/DeliveryLocation/Address` complet pour Chalon
- `PaymentMeans/PaymentChannelCode=IBAN`
- `InvoiceLine/DocumentReference`, `TaxTotal/TaxSubtotal`, `DeliveryTerms/DeliveryLocation/ID=OFFICIER_POL_JUD`
- `AdditionalDocumentReference` de type `AUT` avec ZIP base64 contenant un PDF par réquisition

**Limites de la preuve :** l'intégration de 3 GAV Chalon ne prouve pas l'acceptation d'un lot ITT, prélèvement ou Mâcon. Mâcon doit rester bloqué tant que son adresse exacte et un modèle accepté ne sont pas établis. Ne jamais intégrer les photos, les références personnelles, ou les coordonnées bancaires dans ce dépôt public.

## Contrôle obligatoire avant nouvelle livraison
1. Syntaxe JavaScript des scripts, XML bien formé et validation UBL/XSD si possible.
2. Comparaison structurelle automatique de la sortie avec le modèle intégré, en ignorant uniquement les champs variables légitimes.
3. Vérification des montants et des fichiers PDF/ZIP par réquisition.
4. Essai réel Chorus Pro : seul le statut « intégré » confirme l'acceptation.
