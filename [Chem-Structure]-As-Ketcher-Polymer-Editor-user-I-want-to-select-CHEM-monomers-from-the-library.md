| As                          | I want                                          | so that                                                      |
| :-------------------------- | :---------------------------------------------- | :----------------------------------------------------------- |
| Ketcher Polymer editor user | to select CHEM monomer from the monomer library | I can use it as an element for building the CHEM structure and enriching Peptide and RNA polymers on the canvas |

#### 1. Context

This user story represents the first step of the process of peptide creation in the Ketcher peptide editor. 

Glossary: [Peptide Glossary](https://github.com/epam/ketcher/wiki/Polymer-Glossary) 

#### 3. Assumptions

####  4. Additional information (optional)

#### 8. Acceptance Criteria



| **#** | **User Group**              | **GIVEN**                                                    | **WHEN**                                                     | **THEN**                                                     |
| ----- | --------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
|       | Ketcher Polymer editor User | Polymer editor mode of the Ketcher enabled <br> AND <br>CHEM monomer library section is selected | clicking on the monomer presented in the CHEM section        | Ketcher highlights in the library panel                      |
|       |                             | polymer editor mode of the Ketcher enabled AND there is highlighted monomer in the monomer library panel | clicking on the empty place of the canvas                    | Ketcher adds highlighted monomer to the canvas in the contracted view using for canvas object the same icon that was used for the monomer library <br>AND <br>the same monomer stays highlighted in the monomer library <br>AND <br>this newly added monomer is considered a CHEM chain and this chain receives the number in accordance with the rules <br> AND <br> this monomer receives number 1 in the chain |
| 3     |                             |                                                              | clicking on the other CHEM monomer on the canvas with the same amount of connection points | Ketcher replaces the monomer with the highlighted one <br> AND <br> all other canvas elements are staying the same, including the bonds for this replaced monomer <br>AND <br> newly replaced monomer receives the same connection points in the same status as the replaced one had  <br>AND <br>chains and their enumeration stays the same <br>AND <br>monomer's enumeration stays the same |
| 4     |                             |                                                              | clicking on the other Peptide monomer on the canvas with the LESSER amount of connection points |                                                              |
| 5     |                             |                                                              | clicking on the other Peptide monomer on the canvas with MORE amount of connection points |                                                              |
| 6     |                             |                                                              | clicking on the monomer of different from CHEM type on the canvas | Ketcher does not change the objects on the canvas <br> AND <br> Ketcher shows the indication that this kind of replacement is not available |