| As                          | I want                             | so that                                                      |
| :-------------------------- | :--------------------------------- | :----------------------------------------------------------- |
| Ketcher peptide editor user | to add bonds between CHEM monomers | I can reflect atom connections existing in real life molecules with the CHEM monomers |

#### 1. Context

Glossary: [Peptide Glossary](https://github.com/epam/ketcher/wiki/Polymer-Glossary) 

#### 3. Assumptions


####  4. Additional information (optional)


#### 8. Acceptance Criteria



| **#** | **User Group**              | **GIVEN**                                                    | **WHEN**                       | **THEN**                                                     |
| ----- | --------------------------- | ------------------------------------------------------------ | ------------------------------ | ------------------------------------------------------------ |
| 1     | Ketcher Polymer editor User | There are at least 2 CHEM monomers on the canvas with 1 empty connection point for each of them | dragging from one to the other | Ketcher visualize the line representing the peptide bond on the canvas when dragging<br/>AND<br/>when dropping Ketcher visualize the line from one monomer to the other on the canvas with the ends attached to monomers<br/>AND<br/>Ketcher aligns the monomers in accordance with the Business Rules table <br/>AND<br/>Ketcher creates bond<br/>AND<br/>Ketcher selects empty connection points from each of the monomers and marks them as occupied <br>AND<br/>Ketcher considers results as a 2 separate chains *(basically, this means we just don't change chain arrangement on the canvas since each single CHEM monomer is a chain and only possible CHEM chain)* |
|       |                             | There are at least 2 CHEM monomers on the canvas with  empty connection points for each of them  <br>AND <br> at least one of them has more then 1 connection point | dragging from one to the other | Ketcher visualize the line representing the peptide bond on the canvas when dragging<br/>AND<br/>when dropping Ketcher visualize the line from one monomer to the other on the canvas with the ends attached to monomers <br> AND <br>Ketcher displays the message for the user with the ability to select the connection points for bond creation<br/>AND<br/>Ketcher displays: monomers names and structure and provides the ability to select from the free connection points of each of the monomer<br/>AND<br/>when the user confirms the selection THEN<br/>Ketcher does not change chain arrangement on the canvas<br/>AND<br/>creates the bond using the connection points selected by the user |
|       |                             | There are at least 2 CHEM monomers on the canvas with at least one of them not having free connection points | dragging from one to the other | Ketcher visualize the line representing the peptide bond on the canvas when dragging<br/>AND<br/>when dropping Ketcher removes the line from the canvas<br/>AND<br/>Ketcher indicates that there are no connection points available with the mention of exact monomer on the canvas not having the connection points available with the text "We can't connect those monomers: \name of the monomer without free connection point\ does not have free connection points" |