

| As                          | I want                                                   | so that                                                      |
| :-------------------------- | :------------------------------------------------------- | :----------------------------------------------------------- |
| Ketcher polymer editor user | to work with the monomer of CHEM type in monomer library | I can view, explore, and select proper monomers to represent small organic molecules that are not or Peptide and RNA type on the canvas |

#### 1. Context

Glossary: [Polymer Glossary](https://github.com/epam/ketcher/wiki/Polymer-Glossary) 

Monomers of Chem type in Monomer library will represent the generic monomers that can form the polymer of CHEM type and be linked with Peptide and RNA chains. 

CHEM chain can only consist of one Chem monomer.

#### 3. Assumptions

| **ID** | **Assumption**                                               |
| ------ | ------------------------------------------------------------ |
| 1      | Ketcher Polymer editor will supply default set of CHEM monomers with the most popular monomers |

####  4. Additional information (optional)

#### 8. Acceptance Criteria



| **#** | **User Group**              | **GIVEN**                                                    | **WHEN**                                | **THEN**                                                     |
| ----- | --------------------------- | ------------------------------------------------------------ | --------------------------------------- | ------------------------------------------------------------ |
| 1     | Ketcher Polymer editor User | Polymer editor mode of the Ketcher enabled                   | viewing on the Ketcher Polymer editor   | I immediately see the monomer library with CHEM tab presented <br> AND  <br> I can select the CHEM tab |
| 2     |                             |                                                              | CHEM tab of Monomer library is selected | I see the list of CHEM monomer available sorted by their name<br> AND <br> they all have the same neutral color  <br> AND <br> I immediately see the symbol name of the monomer for each of them <br> AND <br> I can hover on each of the monomers |
| 3     |                             | Peptide editor mode of the Ketcher enabled <br> AND <br>CHEM tab of Monomer library selected | I hover on the CHEM monomer on the tab  | I see the hovering window with the information about the monomer:<br/>\1) Symbol <br/>\2) Name<br/>\3) molecule structure picture representing the molecule with connection points specifically identified, enumerated, and presented and with a transcript of each connection end molecular formula |