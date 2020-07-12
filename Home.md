#### Explanation of Code

###### The customer ledger report created displays all the transactions of a specific customer, in addition to their outstanding balance. The bottom of the report provides debit, credit and balance totals. 

1. Following selection criteria is used to create the report:
Customer Number/ Vendor Number (BSEG-KUNNR: 0100000055), the company code (BESG-BUKRS: 3001) of this customer, and the posting date of the document (BSEG-H_BUDAT: 18.06.2019). 

```ABAP
SELECT-OPTIONS: E_BUDAT FOR BSEG-H_BUDAT.

PARAMETERS: E_KUNNR TYPE BSEG-KUNNR,
            E_BUKRS TYPE BSEG-BUKRS.
```

2. To create the ledger report, we need data from different tables. 
On the basis of this criteria, the address, contact details, as well as financial data to be displayed is selected from the database tables. 

```ABAP
* Customer Name
SELECT SINGLE NAME1
  FROM KNA1
  INTO CORRESPONDING FIELDS OF ADDRESS
  WHERE KUNNR = E_KUNNR.

* Address Number
SELECT SINGLE ADDRNUMBER
  FROM BUT020
  INTO CORRESPONDING FIELDS OF ADDRESS
  WHERE PARTNER = E_KUNNR.

* Address details
SELECT SINGLE HOUSE_NUM1 STREET CITY1 TEL_NUMBER
  FROM ADRC
  INTO CORRESPONDING FIELDS OF ADDRESS
  WHERE ADDRNUMBER = ADDRESS-ADDRNUMBER.

* Credit limit - payment terms
SELECT SINGLE ZTERM
  FROM KNVV
  INTO CORRESPONDING FIELDS OF ADDRESS
  WHERE KUNNR = E_KUNNR.

* Credit limit - payment terms
SELECT SINGLE VTEXT
  FROM TVZBT
  INTO CORRESPONDING FIELDS OF ADDRESS
  WHERE ZTERM = ADDRESS-ZTERM.

* Data relevant to transactions
SELECT *
  FROM BSEG
  INTO CORRESPONDING FIELDS OF TABLE INVOICE
  WHERE KUNNR = E_KUNNR
  AND BUKRS = E_BUKRS
  AND H_BUDAT IN E_BUDAT
  AND KOART = 'D'.

```

Opening balance is attained from ```BAPI_AR_ACC_GETKEYDATEBALANCE```. 

```ABAP
CALL FUNCTION 'BAPI_AR_ACC_GETKEYDATEBALANCE'
  EXPORTING
    COMPANYCODE = E_BUKRS
    CUSTOMER    = E_KUNNR
    KEYDATE     = SEL_DAT "Selection Date-1"
  TABLES
    KEYBALANCE  = IT_KEYBALANCE.
    
READ TABLE IT_KEYBALANCE INTO WA_KEYBALANCE INDEX 1.
BAL = WA_KEYBALANCE-T_CURR_BAL.

  ```
  
A custom table type is created to hold all the data relevant to the report. Creating the table type was important, and simply using a ```Types: Begin of dtyp...``` would not serve the purpose because later, the same table type would be used in smart form as well, for displaying data. 

Once the data is selected from BSEG into table ```invoice```, as mentioned in code above, we have to loop into it to add this data to our other internal table (of custom table type) which holds all the relevant data to be shown in our smart form. 

```ABAP
LOOP AT INVOICE INTO WA_INVOICE.

  WA_INVOICE1-DATE = WA_INVOICE-H_BUDAT.
  WA_INVOICE1-INVC_NO = WA_INVOICE-BELNR.
  WA_INVOICE1-RCPT_NO = WA_INVOICE-AUGBL.
  WA_INVOICE1-BTCH_NO = WA_INVOICE-VBELN.
  WA_INVOICE1-REF_NO = WA_INVOICE-SGTXT.

  CALL FUNCTION 'NET_DUE_DATE_GET'
    EXPORTING
      I_ZFBDT = WA_INVOICE-H_BUDAT
      I_ZBD1T = 0
      I_ZBD2T = 0
      I_ZBD3T = 0
      I_SHKZG = WA_INVOICE-SHKZG
      I_REBZG = WA_INVOICE-BELNR
    IMPORTING
      E_FAEDT = FAEDT.

  WA_INVOICE1-DUE_DAT = FAEDT.

  IF WA_INVOICE-SHKZG EQ 'S'.
    WA_INVOICE1-DBT = WA_INVOICE-DMBTR.
    CLEAR WA_INVOICE1-CRDT.
  ELSEIF WA_INVOICE-SHKZG EQ 'H'.
    WA_INVOICE1-CRDT = WA_INVOICE-DMBTR.
    CLEAR WA_INVOICE1-DBT.
  ENDIF.

  IF SY-TABIX EQ 1.

    WA_INVOICE1-BLNCE = WA_KEYBALANCE-T_CURR_BAL + WA_INVOICE1-DBT - WA_INVOICE1-CRDT.
  ELSE.
    WA_INVOICE1-BLNCE = WA_INVOICE1-BLNCE + WA_INVOICE1-DBT - WA_INVOICE1-CRDT.
  ENDIF.

  APPEND WA_INVOICE1 TO INVOICE1.

ENDLOOP.
```

At the end of this, our corresponding smart form is called from our report to display the data.


```ABAP
CALL FUNCTION 'SSF_FUNCTION_MODULE_NAME'
  EXPORTING
    FORMNAME = 'ZFI_CUST_LEDGR'
  IMPORTING
    FM_NAME  = FORM_NAME.
IF SY-SUBRC <> 0.
* Implement suitable error handling here
ENDIF.


CALL FUNCTION FORM_NAME "'/1BCDWB/SF00000127'
  EXPORTING
    I_KUNNR   = E_KUNNR
    I_BUKRS   = E_BUKRS
    I_CUST    = ADDRESS
    I_BAL     = BAL
    I_DATFROM = E_BUDAT-LOW
    I_DATETO  = E_BUDAT-HIGH
  TABLES
    I_INVOICE = INVOICE1.
IF SY-SUBRC <> 0.
* Implement suitable error handling here
ENDIF.
```