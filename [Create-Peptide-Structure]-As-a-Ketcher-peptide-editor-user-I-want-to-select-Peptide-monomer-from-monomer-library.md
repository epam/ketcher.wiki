| **As** | **I want** | **so that** |
| --- | --- | --- |
| Ketcher polymer editor user  | to select Peptide monomer from the monomer library | I can use it as an element for building the peptide structure |


**1. Context**

This user story represents the first step of the process of peptide creation in the Ketcher polymer editor.

Glossary: [Polymer Glossary](https://github.com/epam/ketcher/wiki/Polymer-Glossary)

**3. Assumptions**

| **ID** | **Assumption** |
| --- | --- |
| 1 | Peptide type monomers are the most important ones in terms of peptide editing 

**4. Additional information (optional)**

Minimal list of peptide monomers should contain the amino acids

**8. Acceptance Criteria**

| **#** | **User Group** | **GIVEN** | **WHEN** | **THEN** |
| --- | --- | --- | --- | --- |
|1|Ketcher polymer editor User | polymer editor mode of the Ketcher enabled | viewing on the tool panel | I immediately see the monomer library panel <br> AND <br> LIst of peptide monomers are displayed  
|2 | | | clicking on the monomer in the monomer library panel | this monomer is highlighted in the library panel
 |3| | polymer  editor mode of the Ketcher enabled <br> AND <br> there is highlighted monomer in the monomer library panel | clicking on the empty place of the canvas | Ketcher adds highlighted monomer to the canvas in the contracted view using for canvas object the same icon that was used for the monomer library <br> AND <br> the same monomer stays highlighted in the monomer library <br> AND <br> this newly added monomer is considered a chain and this chain receives the number in accordance with the rules <Br> AND <Br> this monomer receives number 1 in the chain |
|3| ||clicking on the other Peptide monomer on the canvas with the same amount of connection points | Ketcher replaces the monomer with the highlighted one <br> AND <br> all other canvas elements are staying the same, including the bonds for this replaced monomer <br> AND <br> newly replaced monomer receives the same connection points in the same status as the replaced one had <br> AND <br> chains and their enumeration stays the sameANDmonomer&#39;s enumeration stays the same |
|4| | | clicking on the other Peptide monomer on the canvas with the LESSER amount of connection points | |
|5| | |clicking on the other Peptide monomer on the canvas with MORE amount of connection points | |
|6 | **IGNORE THIS AC for current development.** | | clicking on the monomer of different from Peptide type on the canvas | Ketcher does not change the objects on the canvas <be> AND <br> Ketcher shows the indication that this kind of replacement is not available |