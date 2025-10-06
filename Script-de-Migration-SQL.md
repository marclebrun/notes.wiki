# Vers DB Locale :

```SQL	
----------------
--- 1. LZREG ---
----------------

UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ClientContactReports'                                                       WHERE NOM = 'DIR_CLIENT_CONTACT_REPORTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ComparePlanningVsProduced'                                                  WHERE NOM = 'DIR_COMPARE_PLANNING_VS_PRODUCED';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ConsoComposants'                                                            WHERE NOM = 'DIR_CONSO_COMPOSANTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\Layouts'                                               WHERE NOM = 'DIR_DOCUMENT_LAYOUTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\AssaAbloy'                                             WHERE NOM = 'DIR_EDI_ASSA_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices'                                                         WHERE NOM = 'DIR_ELECTRONIC_INVOICES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\Confirmations'                                           WHERE NOM = 'DIR_ELECTRONIC_INVOICES_CONFIRMATIONS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\CreditNotes'                                             WHERE NOM = 'DIR_ELECTRONIC_INVOICES_CREDIT_NOTES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\Invoices'                                                WHERE NOM = 'DIR_ELECTRONIC_INVOICES_INVOICES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\PackingLists'                                            WHERE NOM = 'DIR_ELECTRONIC_INVOICES_PACKING_LISTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\ProForma'                                                WHERE NOM = 'DIR_ELECTRONIC_INVOICES_PROFORMA';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - DE.pdf'  WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_DE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - ENG.pdf' WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_EN';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - FR.pdf'  WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_FR';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - NL.pdf'  WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_NE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\Email'                                                 WHERE NOM = 'DIR_EMAIL_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze'                                                       WHERE NOM = 'DIR_EXCEL_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Reorder'                                                     WHERE NOM = 'DIR_EXCEL_TEMPLATES_REORDER';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PhotosPieces\3D'                                                            WHERE NOM = 'DIR_IMAGES_CATALOGUE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PhotosPieces\3D'                                                            WHERE NOM = 'DIR_IMAGES_ETIQUETTES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PhotosPieces\Wire'                                                          WHERE NOM = 'DIR_IMAGES_PLANS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\logos'                                                                      WHERE NOM = 'DIR_IMAGES_GENERAL';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\Html'                                                  WHERE NOM = 'DIR_HTML_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\TauxChange'                                                                 WHERE NOM = 'DIR_MODIF_TAUX_CHANGE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PaquetsAControler'                                                          WHERE NOM = 'DIR_PAQUETS_A_CONTROLER';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\StocksJournaliersLeuze'                                                     WHERE NOM = 'DIR_STOCKS_JOURNALIERS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\RapportsAttachments'                                                        WHERE NOM = 'DIR_RAPPORTS_ATTACHMENTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\StockTakeBobines'                                                           WHERE NOM = 'DIR_STOCK_TAKE_BOBINES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\TraitementProduction'                                                       WHERE NOM = 'DIR_TRAITEMENT_PRODUCTION';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\WeeklyReports'                                                              WHERE NOM = 'DIR_WEEKLY_SAVE_TO';
UPDATE LZREG SET VALEUR = 'C:\data\prglazarus144\ConsoComposants\ConsoComposants.exe'                                       WHERE NOM = 'CONSOCOMPOSANTS_COMMAND';

----------------------------
--- 2.  LZCLI_PROPRIETES ---
----------------------------

UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_INBOX',                   'C:\data\apcodatatest\EDI_FILES\31017_ASSA\INBOX'                         ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_OUTBOX',                  'C:\data\apcodatatest\EDI_FILES\31017_ASSA\OUTBOX'                        ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_RECEIVEDFILES',           'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Received'                      ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_RECEIVEDFILES_ERROR',     'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Received\Not Processed - Error') MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_RECEIVEDFILES_PROCESSED', 'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Received\Processed'            ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_SENTFILES',               'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Sent'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_TEMPLATES',               'C:\data\apcodatatest\ExcelTemplates\Leuze\AssaAbloy'                     ) MATCHING (CLECLIENT, NOM);

UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_INBOX',                   'C:\data\apcodatatest\EDI_FILES\17010 Albodoor SFTP INBOX'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_OUTBOX',                  'C:\data\apcodatatest\EDI_FILES\17010 Albodoor SFTP OUTBOX'                         ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_RECEIVEDFILES',           'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Received'                      ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_RECEIVEDFILES_ERROR',     'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Received\Not Processed - Error') MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_RECEIVEDFILES_PROCESSED', 'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Received\Processed'            ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_SENTFILES',               'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Sent'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_TEMPLATES',               'C:\data\apcodatatest\EDI_FILES\17010 Albodoor Templates'                           ) MATCHING (CLECLIENT, NOM);

UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_INBOX',                   'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\INBOX'                         ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_OUTBOX',                  'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\OUTBOX'                        ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_RECEIVEDFILES',           'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Received'                      ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_RECEIVEDFILES_ERROR',     'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Received\Not Processed - Error') MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_RECEIVEDFILES_PROCESSED', 'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Received\Processed'            ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_SENTFILES',               'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Sent'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_TEMPLATES',               'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Templates'                     ) MATCHING (CLECLIENT, NOM);

------------------------------------------------------------------
--- 3. LZPERSONNEL --- Mettre le password 'x' pour Marc Lebrun ---
------------------------------------------------------------------

update lzpersonnel set pword='59557-52047-66', new_crypt=1 where id=2;

---------------------------------------------------
--- 4. PWREG --- Insérer la clé LEUZE_DEBUG_KEY ---
---------------------------------------------------

INSERT INTO PWREG (CLE, USERID, MOTDEPASSE, DATEHEURE, PROGRAMME, EXPIRATION) VALUES ('LEUZE_DEBUG_KEY', '2', 'x', '190001010000', 'LEUZE', '999999999999');

```


# Vers nouvelle DB Assa :

```SQL	
----------------
--- 1. LZREG ---
----------------

UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ClientContactReports'                                                       WHERE NOM = 'DIR_CLIENT_CONTACT_REPORTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ComparePlanningVsProduced'                                                  WHERE NOM = 'DIR_COMPARE_PLANNING_VS_PRODUCED';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ConsoComposants'                                                            WHERE NOM = 'DIR_CONSO_COMPOSANTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\Layouts'                                               WHERE NOM = 'DIR_DOCUMENT_LAYOUTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\AssaAbloy'                                             WHERE NOM = 'DIR_EDI_ASSA_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices'                                                         WHERE NOM = 'DIR_ELECTRONIC_INVOICES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\Confirmations'                                           WHERE NOM = 'DIR_ELECTRONIC_INVOICES_CONFIRMATIONS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\CreditNotes'                                             WHERE NOM = 'DIR_ELECTRONIC_INVOICES_CREDIT_NOTES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\Invoices'                                                WHERE NOM = 'DIR_ELECTRONIC_INVOICES_INVOICES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\PackingLists'                                            WHERE NOM = 'DIR_ELECTRONIC_INVOICES_PACKING_LISTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\ProForma'                                                WHERE NOM = 'DIR_ELECTRONIC_INVOICES_PROFORMA';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - DE.pdf'  WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_DE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - ENG.pdf' WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_EN';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - FR.pdf'  WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_FR';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ElectronicInvoices\SalesConditions\General Sales Conditions 2019 - NL.pdf'  WHERE NOM = 'DIR_ELECTRONIC_INVOICES_SALES_CONDITIONS_NE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\Email'                                                 WHERE NOM = 'DIR_EMAIL_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze'                                                       WHERE NOM = 'DIR_EXCEL_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Reorder'                                                     WHERE NOM = 'DIR_EXCEL_TEMPLATES_REORDER';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PhotosPieces\3D'                                                            WHERE NOM = 'DIR_IMAGES_CATALOGUE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PhotosPieces\3D'                                                            WHERE NOM = 'DIR_IMAGES_ETIQUETTES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PhotosPieces\Wire'                                                          WHERE NOM = 'DIR_IMAGES_PLANS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\logos'                                                                      WHERE NOM = 'DIR_IMAGES_GENERAL';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\ExcelTemplates\Leuze\Html'                                                  WHERE NOM = 'DIR_HTML_TEMPLATES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\TauxChange'                                                                 WHERE NOM = 'DIR_MODIF_TAUX_CHANGE';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\PaquetsAControler'                                                          WHERE NOM = 'DIR_PAQUETS_A_CONTROLER';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\StocksJournaliersLeuze'                                                     WHERE NOM = 'DIR_STOCKS_JOURNALIERS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\RapportsAttachments'                                                        WHERE NOM = 'DIR_RAPPORTS_ATTACHMENTS';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\StockTakeBobines'                                                           WHERE NOM = 'DIR_STOCK_TAKE_BOBINES';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\TraitementProduction'                                                       WHERE NOM = 'DIR_TRAITEMENT_PRODUCTION';
UPDATE LZREG SET VALEUR = 'C:\data\apcodatatest\WeeklyReports'                                                              WHERE NOM = 'DIR_WEEKLY_SAVE_TO';
UPDATE LZREG SET VALEUR = 'C:\data\prglazarus144\ConsoComposants\ConsoComposants.exe'                                       WHERE NOM = 'CONSOCOMPOSANTS_COMMAND';

----------------------------
--- 2.  LZCLI_PROPRIETES ---
----------------------------

UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_INBOX',                   'C:\data\apcodatatest\EDI_FILES\31017_ASSA\INBOX'                         ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_OUTBOX',                  'C:\data\apcodatatest\EDI_FILES\31017_ASSA\OUTBOX'                        ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_RECEIVEDFILES',           'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Received'                      ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_RECEIVEDFILES_ERROR',     'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Received\Not Processed - Error') MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_RECEIVEDFILES_PROCESSED', 'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Received\Processed'            ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_SENTFILES',               'C:\data\apcodatatest\EDI_FILES\31017_ASSA\Sent'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('31017', 'DIR_EDI_TEMPLATES',               'C:\data\apcodatatest\ExcelTemplates\Leuze\AssaAbloy'                     ) MATCHING (CLECLIENT, NOM);

UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_INBOX',                   'C:\data\apcodatatest\EDI_FILES\17010 Albodoor SFTP INBOX'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_OUTBOX',                  'C:\data\apcodatatest\EDI_FILES\17010 Albodoor SFTP OUTBOX'                         ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_RECEIVEDFILES',           'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Received'                      ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_RECEIVEDFILES_ERROR',     'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Received\Not Processed - Error') MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_RECEIVEDFILES_PROCESSED', 'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Received\Processed'            ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_SENTFILES',               'C:\data\apcodatatest\EDI_FILES\17010 Albodoor LOCAL\Sent'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('17010', 'DIR_EDI_TEMPLATES',               'C:\data\apcodatatest\EDI_FILES\17010 Albodoor Templates'                           ) MATCHING (CLECLIENT, NOM);

UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_INBOX',                   'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\INBOX'                         ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_OUTBOX',                  'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\OUTBOX'                        ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_RECEIVEDFILES',           'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Received'                      ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_RECEIVEDFILES_ERROR',     'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Received\Not Processed - Error') MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_RECEIVEDFILES_PROCESSED', 'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Received\Processed'            ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_SENTFILES',               'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Sent'                          ) MATCHING (CLECLIENT, NOM);
UPDATE OR INSERT INTO LZCLI_PROPRIETES (CLECLIENT, NOM, VALEUR) VALUES ('15006', 'DIR_EDI_TEMPLATES',               'C:\data\apcodatatest\EDI_FILES\15006_LONEVAG\Templates'                     ) MATCHING (CLECLIENT, NOM);

------------------------------------------------------------------
--- 3. LZPERSONNEL --- Mettre le password 'x' pour Marc Lebrun ---
------------------------------------------------------------------

update lzpersonnel set pword='59557-52047-66', new_crypt=1 where id=2;

---------------------------------------------------
--- 4. PWREG --- Insérer la clé LEUZE_DEBUG_KEY ---
---------------------------------------------------

INSERT INTO PWREG (CLE, USERID, MOTDEPASSE, DATEHEURE, PROGRAMME, EXPIRATION) VALUES ('LEUZE_DEBUG_KEY', '2', 'x', '190001010000', 'LEUZE', '999999999999');

```

