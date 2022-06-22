The formloco drag-n-drop designer produces a form object that contains these component types: `Form Controls, IoT Widgets, Connectors and Micro Apps`. All forms adhere to the same JSON structure.
```
{
  "id": ...,
  "form_id": "...",
  "tenant_id": "...",
  "form": {
    "name": "...",
    "labels": "...",
    "columns": "...",
    "details": "...",
    "controls": "...",
    "pin": "...",
    "date_last_access": "...",
    "date_created": "...",
    "date_archived": null,
  "user_created": {
    "email": "...",
    "date_created": "..."
  },
  "user_updated": {
    "email": "...",
    "last_name": "...",
    "first_name": "..."
  },
  "is_data": false,
  "is_published": true,
  "user_archived": null
}

For forms that have many checkboxes or radio buttons, it might be faster to edit the form with Visual Studio or anther editor. Use the drag-n-drop studio to download a json template to your computer, edit the file directly, then import your changes to create a new form.

Here is a breakdown of the form json.

The json object is comprised of a form_id, tenant_id, the form and if you go to the bottom of the object you will find the encrypted PIN along with house-keeping items like date_created, user_updated, etc.

The form json is comprised of columns, controls array, details array, labels, and name. columns and labels along with the house-keeping items are generated upon import. The controls array represents the type of control that will render on the page. The details array controls contains the details about the control itself.

Completing a valid import requires the number of rows in both the controls and details arrays are equal. The other constraint is that each control requires a unique formControlName prefaced with the type of control.

With this understanding, we have found for forms such as the one below, it is better to start out with the design studio by adding a few checkboxes and radio buttons and the Save as Template to get the json and then edit it directly. The import will check for validity of the json object.

You can copy the code below and import it into formloco to see the form in action.

{
  "id": 74,
  "form_id": "6f4da8e6-6143-4770-8711-0d12886ac08e",
  "tenant_id": "97ca366d-9363-4356-ba14-4d02fa73a6fb",
  "form": {
    "name": "Shop / Yard Inspection",
    "labels": "[\"Deficiency\",\"Corrective Action\",\"Do fire extinguishers and their placement meet regulatory standards?\",\"Is signage visible and in good condition?\",\"Is the extinguisher type appropriate?\",\"Are inspections up-to-date?\",\"Are Annual Fire Extinguisher training requirements up-to-date?\",\"Is flammable material storage marked accordingly?\",\"Is area around extinguishers clear from obstructing access?\",\"Is No Smoking signs posted as per regulatory guidelines and designated smoking areas identified and posted?\",\"Are fire alarm (present, adequate) and tests of ERP performed and documented?\",\"Are exits (all main exits) easily identified?\",\"Are site specific hazards identified?\",\"Are site specific PPE requirements identified?\",\"Are building and yard entrances identified?\",\"Are visitor requirements (i.e.: sign in at office) identified?\",\"Are speed signs (i.e.: 10mph) posted?\",\"Are Noise level warnings posted?\",\"Are overhead door hazards identified?\",\"Are proper waste receptacles used and emptied daily?\",\"Are used rags placed in proper receptacles with lid?\",\"Are waste products segregated and marked?\",\"Are tools put away when not in use?\",\"Is equipment stored properly (no debris, put away when not in use)?\",\"Are spills cleaned immediately?\",\"Are air and liquid leaks fixed immediately?\",\"Is floor free of slip or trip hazards?\",\"Are work benches clean and all items put away?\",\"Are hallways stairways and aisles clear?\",\"Is lighting level adequate?\",\"Is the building condition acceptable?\",\"Are electrical panels kept closed and all breakers marked?\",\"Are storage areas and racks in good condition and marked with load capacity?\",\"Are air quality and airborne hazards identified, addressed, and well ventilated?\",\"Are inspections on ventilation systems current and up-to-date?\",\"Is emergency lighting in place?\",\"Are HSE bulletin boards located where employees can read them?\",\"Are safety signs in good condition, legible, and the right color?\",\"Are transformers clearly identified and LOTO systems in place in the event of emergency shut downs?\",\"Are aisles and walkways free and clear of obstructions?\",\"Have yard safety policies been reviewed and are they understood?\",\"Is the noise level within an acceptable range?\",\"Are tool control labels/buttons legible and in good condition?\",\"Is welding equipment in good condition?\",\"Is welding area defined?\",\"Are guards & barriers in place and being used?\",\"Is oxy/acetylene equipment in good condition (hoses, flash back arrestors)?\",\"Are bottles closed and regulators bled off when not in use?\",\"Are damaged hand tools identified, removed from service and destroyed?\",\"Is PPE being used when required?\",\"Are hand tools being used as per their design?\",\"Are tools in good condition, and put away when not in use?\",\"Is PPE being used when required?\",\"Are tools in good condition, and put away when not in use?\",\"Are power tools inspected before use?\",\"Are power tools properly grounded?\",\"Are power tools guarded and/or manufacturers safety devices in place?\",\"Are power tool plugs in good condition?\",\"Is there a LOTO system in place when required?\",\"Are fixed power tools properly secured?\",\"Are defective power tools identified, removed from service and destroyed??\",\"Are tools in good condition, and put away when not in use?\",\"Is PPE being used when required?\",\"Are defective air tools identified, removed from service and destroyed?\",\"Are air tools being used as per their design?\",\"Are tools being used at the proper pressure?\",\"Are ladders inspected regularly?\",\"Are ladders in good condition?\",\"Are ladders stored properly when not in use?\",\"Is there a ladder safety program in place?\",\"Are ladders being used properly?\",\"Do fixed ladders meet regulatory standards?\",\"Are SDS current and available?\",\"Are labels current and complete?\",\"Are placards current and complete?\",\"Is PPE available?\",\"Are Eye Wash, Shower, and First Aid available and immediately accessible to the chemical areas?\",\"Is containment available (in case of a leak)?\",\"Are handling procedures in place and communicated?\",\"Are Compressed Gas Cylinders chained and stored properly?\",\"Are SDS current and available?\",\"Is training current and records available?\",\"Is labeling current and legible?\",\"Are proper handling procedures and PPE used as required?\",\"Is there a documented HAZCOM/WHMIS procedure in place?\",\"Is proper ventilation in place, if required?\",\"Is respiratory protection training and equipment available?\",\"Is worker knowledge and training up-to-date?\",\"Are placards current and complete?\",\"Is documentation current and complete?\",\"Are Exemption Permits current?\",\"Does the facility have a waste management plan?\",\"Are regulatory reports being filed as needed?\",\"Are records of fuel consumption, solvent and other significant chemicals kept per regulations?\",\"Is there a facility waste/energy reduction plan in place?\",\"Are there areas designed and designated for accumulation and storage of waste?\",\"Is hazardous waste stored as per regulations?\",\"Is all chemical waste storage covered and intact to prevent spills?\",\"Are waste materials properly disposed of?\",\"Is shipping documentation sent with waste disposal?\",\"Are all other regulatory permits in place and current?\",\"Are oily rags and combustible waste stored as per regulations?\",\"Is the ERP for waste management and spill control available and understood?\",\"Does the district have the discharge/control permits as required?\",\"Does the facility have required monitoring, inspection, and control measures in place?\",\"Are yard safety policies known and adhered to?\",\"Is appropriate PPE being used in the yard?\",\"Are employees in the yard properly dressed?\",\"Are walkways clean and clear?\",\"Are hazards being identified, reported and controlled?\",\"Are speed limits clearly identified and posted (1Okmh/1Omph)?\",\"Are employees following IRP 12 (land guides)?\",\"Are visitors following our policies?\",\"Yard condition (ruts, pot holes, garbage, spills)?\"]",
    "columns": "id int4 NOT NULL DEFAULT nextval(`id_seq`::regclass), user_updated varchar , user_created varchar , user_archived jsonb , date_updated timestamp , date_archived timestamp , date_created timestamp, Textarea1251 varchar,Textarea1261 varchar,Radio01 varchar,Radio02 varchar,Radio03 varchar,Radio04 varchar,Radio05 varchar,Radio06 varchar,Radio07 varchar,Radio08 varchar,Radio09 varchar,Radio10 varchar,Radio11 varchar,Radio12 varchar,Radio13 varchar,Radio14 varchar,Radio15 varchar,Radio16 varchar,Radio17 varchar,Radio18 varchar,Radio19 varchar,Radio20 varchar,Radio21 varchar,Radio22 varchar,Radio23 varchar,Radio24 varchar,Radio25 varchar,Radio26 varchar,Radio27 varchar,Radio28 varchar,Radio29 varchar,Radio30 varchar,Radio31 varchar,Radio32 varchar,Radio33 varchar,Radio34 varchar,Radio35 varchar,Radio36 varchar,Radio37 varchar,Radio38 varchar,Radio39 varchar,Radio40 varchar,Radio41 varchar,Radio42 varchar,Radio43 varchar,Radio44 varchar,Radio45 varchar,Radio46 varchar,Radio47 varchar,Radio48 varchar,Radio49 varchar,Radio50 varchar,Radio51 varchar,Radio52 varchar,Radio53 varchar,Radio54 varchar,Radio55 varchar,Radio56 varchar,Radio57 varchar,Radio58 varchar,Radio59 varchar,Radio60 varchar,Radio61 varchar,Radio62 varchar,Radio63 varchar,Radio64 varchar,Radio65 varchar,Radio66 varchar,Radio67 varchar,Radio68 varchar,Radio69 varchar,Radio70 varchar,Radio71 varchar,Radio72 varchar,Radio73 varchar,Radio74 varchar,Radio75 varchar,Radio76 varchar,Radio77 varchar,Radio78 varchar,Radio79 varchar,Radio80 varchar,Radio81 varchar,Radio82 varchar,Radio83 varchar,Radio84 varchar,Radio85 varchar,Radio86 varchar,Radio87 varchar,Radio88 varchar,Radio89 varchar,Radio90 varchar,Radio91 varchar,Radio92 varchar,Radio93 varchar,Radio94 varchar,Radio95 varchar,Radio96 varchar,Radio97 varchar,Radio98 varchar,Radio99 varchar,Radio100 varchar,Radio101 varchar,Radio102 varchar,Radio103 varchar,Radio104 varchar,Radio105 varchar,Radio106 varchar,Radio107 varchar,Radio108 varchar,Radio109 varchar,Radio110 varchar,Radio111 varchar,Radio112 varchar,PRIMARY KEY(id)",
    "details": [
      {
        "type": "Textarea",
        "error": "Required Field",
        "label": "Deficiency",
        "types": "text",
        "required": false,
        "appearance": "outline",
        "placeholder": "Enter Deficency",
        "formControlName": "Textarea1251"
      },
      {
        "type": "Textarea",
        "error": "Required Field",
        "label": "Corrective Action",
        "types": "text",
        "required": false,
        "appearance": "outline",
        "placeholder": "Enter Corrective Action",
        "formControlName": "Textarea1261"
      },
      {
        "type": "Label",
        "label": "Fire Prevention",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Do fire extinguishers and their placement meet regulatory standards?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio01"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is signage visible and in good condition?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio02"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is the extinguisher type appropriate?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio03"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are inspections up-to-date?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio04"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are Annual Fire Extinguisher training requirements up-to-date?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio05"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is flammable material storage marked accordingly?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio06"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is area around extinguishers clear from obstructing access?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio07"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is No Smoking signs posted as per regulatory guidelines and designated smoking areas identified and posted?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio08"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are fire alarm (present, adequate) and tests of ERP performed and documented?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio09"
      },
      {
        "type": "Label",
        "label": "Signage",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are exits (all main exits) easily identified?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio10"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are site specific hazards identified?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio11"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are site specific PPE requirements identified?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio12"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are building and yard entrances identified?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio13"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are visitor requirements (i.e.: sign in at office) identified?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio14"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are speed signs (i.e.: 10mph) posted?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio15"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are Noise level warnings posted?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio16"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are overhead door hazards identified?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio17"
      },
      {
        "type": "Label",
        "label": "Housekeeping",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are proper waste receptacles used and emptied daily?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio18"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are used rags placed in proper receptacles with lid?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio19"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are waste products segregated and marked?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio20"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are tools put away when not in use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio21"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is equipment stored properly (no debris, put away when not in use)?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio22"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are spills cleaned immediately?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio23"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are air and liquid leaks fixed immediately?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio24"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is floor free of slip or trip hazards?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio25"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are work benches clean and all items put away?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio26"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are hallways stairways and aisles clear?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio27"
      },
      {
        "type": "Label",
        "label": "Working Environment",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is lighting level adequate?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio28"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is the building condition acceptable?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio29"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are electrical panels kept closed and all breakers marked?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio30"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are storage areas and racks in good condition and marked with load capacity?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio31"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are air quality and airborne hazards identified, addressed, and well ventilated?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio32"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are inspections on ventilation systems current and up-to-date?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio33"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is emergency lighting in place?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio34"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are HSE bulletin boards located where employees can read them?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio35"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are safety signs in good condition, legible, and the right color?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio36"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are transformers clearly identified and LOTO systems in place in the event of emergency shut downs?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio37"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are aisles and walkways free and clear of obstructions?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio38"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Have yard safety policies been reviewed and are they understood?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio39"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is the noise level within an acceptable range?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio40"
      },
      {
        "type": "Label",
        "label": "Hand/Power Tools and Equipment",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are tool control labels/buttons legible and in good condition?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio41"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is welding equipment in good condition?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio42"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is welding area defined?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio43"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are guards & barriers in place and being used?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio44"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is oxy/acetylene equipment in good condition (hoses, flash back arrestors)?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio45"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are bottles closed and regulators bled off when not in use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio46"
      },
      {
        "type": "Label",
        "label": "Hand Tools",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are damaged hand tools identified, removed from service and destroyed?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio47"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is PPE being used when required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio48"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are hand tools being used as per their design?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio49"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are tools in good condition, and put away when not in use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio50"
      },
      {
        "type": "Label",
        "label": "Electric Tools",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is PPE being used when required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio51"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are tools in good condition, and put away when not in use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio52"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are power tools inspected before use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio53"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are power tools properly grounded?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio54"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are power tools guarded and/or manufacturers safety devices in place?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio55"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are power tool plugs in good condition?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio56"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is there a LOTO system in place when required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio57"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are fixed power tools properly secured?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio58"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are defective power tools identified, removed from service and destroyed??",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio59"
      },
      {
        "type": "Label",
        "label": "Air Tools",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are tools in good condition, and put away when not in use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio60"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is PPE being used when required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio61"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are defective air tools identified, removed from service and destroyed?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio62"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are air tools being used as per their design?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio63"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are tools being used at the proper pressure?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio64"
      },
      {
        "type": "Label",
        "label": "Ladders / Scaffolding",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are ladders inspected regularly?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio65"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are ladders in good condition?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio66"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are ladders stored properly when not in use?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio67"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is there a ladder safety program in place?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio68"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are ladders being used properly?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio69"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Do fixed ladders meet regulatory standards?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio70"
      },
      {
        "type": "Label",
        "label": "Chemical / Gas Storage",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are SDS current and available?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio71"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are labels current and complete?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio72"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are placards current and complete?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio73"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is PPE available?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio74"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are Eye Wash, Shower, and First Aid available and immediately accessible to the chemical areas?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio75"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is containment available (in case of a leak)?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio76"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are handling procedures in place and communicated?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio77"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are Compressed Gas Cylinders chained and stored properly?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio78"
      },
      {
        "type": "Label",
        "label": "Hazardous Materials Handling",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are SDS current and available?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio79"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is training current and records available?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio80"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is labeling current and legible?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio81"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are proper handling procedures and PPE used as required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio82"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is there a documented HAZCOM/WHMIS procedure in place?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio83"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is proper ventilation in place, if required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio84"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is respiratory protection training and equipment available?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio85"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is worker knowledge and training up-to-date?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio86"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are placards current and complete?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio87"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is documentation current and complete?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio88"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are Exemption Permits current?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio89"
      },
      {
        "type": "Label",
        "label": "Environmental / Waste Management",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Does the facility have a waste management plan?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio90"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are regulatory reports being filed as needed?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio91"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are records of fuel consumption, solvent and other significant chemicals kept per regulations?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio92"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is there a facility waste/energy reduction plan in place?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio93"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are there areas designed and designated for accumulation and storage of waste?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio94"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is hazardous waste stored as per regulations?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio95"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is all chemical waste storage covered and intact to prevent spills?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio96"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are waste materials properly disposed of?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio97"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is shipping documentation sent with waste disposal?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio98"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are all other regulatory permits in place and current?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio99"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are oily rags and combustible waste stored as per regulations?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio100"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is the ERP for waste management and spill control available and understood?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio101"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Does the district have the discharge/control permits as required?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio102"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Does the facility have required monitoring, inspection, and control measures in place?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio103"
      },
      {
        "type": "Label",
        "label": "Yard",
        "fontValue": "mat-headline"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are yard safety policies known and adhered to?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio104"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Is appropriate PPE being used in the yard?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio105"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are employees in the yard properly dressed?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio106"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are walkways clean and clear?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio107"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are hazards being identified, reported and controlled?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio108"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are speed limits clearly identified and posted (1Okmh/1Omph)?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio109"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are employees following IRP 12 (land guides)?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio110"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Are visitors following our policies?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio111"
      },
      {
        "type": "Radio",
        "error": "My Field is required",
        "label": "Yard condition (ruts, pot holes, garbage, spills)?",
        "required": false,
        "radioArray": [
          {
            "label": "YES",
            "value": "YES",
            "labelPosition": "after"
          },
          {
            "label": "NO",
            "value": "NO",
            "labelPosition": "after"
          },
          {
            "label": "N/A",
            "value": "NA",
            "labelPosition": "after"
          }
        ],
        "formControlName": "Radio112"
      }
    ],
    "controls": [
      {
        "type": "Textarea",
        "label": "Textarea"
      },
      {
        "type": "Textarea",
        "label": "Textarea"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Label",
        "label": "Label"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      },
      {
        "type": "Radio",
        "label": "Radio"
      }
    ]
  },
  "pin": "U2FsdGVkX18D9/6ieMspkKQv3mWibwfZ0YWkFZuhG/8=",
  "date_last_access": "2021-01-05T19:21:29.766Z",
  "date_created": "2021-01-05T19:21:29.766Z",
  "date_archived": null,
  "user_created": {
    "email": "polly@formloco.com",
    "date_created": "2021-01-05T19:21:29.142Z"
  },
  "user_updated": {
    "email": "bclayton403@gmail.com",
    "last_name": null,
    "first_name": null
  },
  "is_data": false,
  "is_published": true,
  "user_archived": null
}```