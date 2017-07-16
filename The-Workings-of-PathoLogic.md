## Questions related to How Pathologic Works 
### The Pathway Tools Pathway Prediction Algorithm
--Peter D. Karp, MarioLatendresse and  Ron Caspi

1. What are the two phases of the PathoLogic algorithm? what each phases do?

2. what are the two fields that MetaCyc contains, which significantly increases the predictive accuracy of the PathoLogic?

_**Answer:**_ The two fields in MetaCyc that increases the predictive accuracy of the PathoLogic are:
i) expected taxonomic range of each pathway
ii) List of key reactions of pathways

3. Which component of the pathway tools software performs prediction of metabolic pathways in sequenced and annotated genomes?

_**Answer:**_ PathoLogic

4. How enzymes from genes ensure a metabolic reaction? what if the metabolites are absent and only enzymes present?

5. what does reactome inference phase do?

6. what does the pathway inference phase (2nd phase) do?

7. "Pathways are recognised based on the enzymes present in the genome." is there any alternative ways to recognise pathways in an organism?

8. describe briefly, the metabolic pathway prediction algorithm used by the pathway tools software.

9. what is Escherichia Coli and describe their importance in biosphere.

10. why pathway tools do not perform sequence analysis and do not predict the functions of the proteins in a genome? which tools does that?

11. List down the many available genome annotation pipelines.

12. "Pathway tools contains several computational inference components which are called PathoLogic." what does computational inference component meant here?

13. why curators sometimes divide pathways into smaller segments that correspond to atomic units conserved by evolution?

14. Explain this example: imagine that organism A contain a linear pathway P1, consisting of six consecutive reactions, R1-R6. imagine, however that organism B contains a smaller portion of P1 consisting of reactions, R4-R6, which we call P2. If P1 were present in MetaCyc and we were performing a pathway prediction in organism B and B contained enzymes for reactions R4-R6, we would predict P1 as present in B. However, this inference would be incorrect because B in fact contains the shorter pathway P2. when MetaCyc curators encounter this situation, they define pathway P2 in MetaCyc and a new pathway P3 consisting of reactions R1-R3. Pathway P1 will be redefined as a superpathway containing P2 and P3. In this way, PathoLogic can properly recognise whichever of P1,P2 or P3 is present in a given genome.

15. 