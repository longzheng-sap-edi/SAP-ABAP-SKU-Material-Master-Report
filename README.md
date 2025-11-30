# SAP-ABAP-SKU-Material-Master-Report
SAP ABAP SKU Material Master Report
<img width="874" height="469" alt="image" src="https://github.com/user-attachments/assets/2f80f385-0ddd-4ce8-8f1a-b5c03ec45b4b" />


<img width="926" height="339" alt="image" src="https://github.com/user-attachments/assets/aeb38998-da4a-4bd8-94f5-4348a619dfd8" />

<img width="556" height="405" alt="image" src="https://github.com/user-attachments/assets/174bc6e1-f575-4459-a565-458ce1edb9ec" />

REPORT zmmr_023 MESSAGE-ID zmm01.

*----------------------------------------------------------------------*
* INCLUDE
*----------------------------------------------------------------------*
INCLUDE: zmmr_023_data,
         zmmr_023_form.

AT SELECTION-SCREEN ON s_vkorg.
* Check sales org.
  PERFORM check_sales_org.

*----------------------------------------------------------------------*
* START-OF-SELECTION
*----------------------------------------------------------------------*
START-OF-SELECTION.
* Get data
  PERFORM frm_get_data.

* Display report
  PERFORM frm_display_report.
