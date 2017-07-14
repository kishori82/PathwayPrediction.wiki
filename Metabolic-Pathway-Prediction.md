
## Questions related to pathways and their predictions
```diff
- 1. What is a metabolic pathway?
```
_**Answer**_: Well accepted definition describes a metabolic pathway as a series of enzyme-catalyzed chemical reactions occurring within an organism, in which a principal chemical is modified. 

2. What is the site containing metabolic information?

**_Answer_**: MetaCyc

3. Who are the curators of MetaCyc database?

_**Answer**_  The biochemists and bioinformaticians at the Bioinformatics Research Group at SRI International. The group is led by Dr. Peter Karp.  https://www.sri.com/about/people/peter-karp

4. what is a pathway based framework?

5. How is MetaCyc used as a template for pathway prediction software?

_**Answer**_ The annotations from the samples are used to predict the reactions (reactome) in MetaCyc that are _potentially_ present in the sample. Assuming the presence of these reactions the base pathways are predicted using the algorithm PathoLogic, which is a part of the PathwayTools.  The predicted pathways for sample is stored in a format called Pathways Genome DataBase (PGDB), which can be navigated using the Pathways Tools software. The description of the PathoLogic algorithm is here https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3368424/pdf/sigs.1794338.pdf

6. How much quantity and variety of sequenced genome available in biocyc.org ?

_**Answer**_  PGDBs for more than a few thousand types of micro-organisms are available.

7. What are the utilities of pathways to users of MetaCyc and what are the utilities of the pathways to pathway prediction software?

8. How do we classify pathways within a broader pathway ontology and what is meant by "broader pathway ontology"? What are the challenges to classify pathways?

9. What are the rules that have been developed by MetaCyc curators as they make decisions regarding the representation and classification of metabolic pathway information in MetaCyc?

10. What are the consequences of these decisions in regard to pathway prediction in new species?

11. What are metabolic enzymes and how it relates to pathways in a living organism?

12. what are sequenced and annotated genomes?

_**Answers**_  The genomes that are sequenced in a sequencing machine can be identified or annotated for functional and taxonomic information. Usually, this is done by predicting ORF and then BLASTing them against protein reference databases such as KEGG, COG SEED, SwissProt, SwissRef, etc.

13. What are being described in this review paper about some of the challenges that we face while curating and categorising metabolic pathways in the MetaCyc database and challenges while predicting the presence of these pathways in the various organisms that make up the biocyc collection of pathway/genome database.

14. what are the guidelines and solutions they have developed to deal with these challenges?

15. what are some well definded key pathways of central metabolism, such as glycolysis and citric acid cycle?

16. What is meant by "...reveals that uniformity in pathway description is limited because the metabolic network inside a living cell is very complex." ?

17. what is the difference between biosynthetic pathways and degradative pathways?

18. what is meant by ontology design?

19. How are biochemical start and end points determined when attempting to describe
a metabolic pathway?

20. How pathway is described using essential subset of enzymes required to achieve a particular
biochemical goal?

21. How the potential problem that arises when specifying pathways in that manner due to the fact
that many of the pathways will contain large overlapping segments is overcome?

22. is redundancy really undesired quality in a database of metabolic pathways?

23. how do we overcome redundancy in metabolic pathways?

_**Answer:**_ by replacing repeated pathway segments with pathway links, we eliminate the redundancy in 
encoding the data.

24. what is the concept of super-pathways to enable users to see the full pathway in one diagram?

25. what are non-super pathways aka.? 

_**Answer**_: base pathways.

26. can we define as many super-pathways as we find useful? 

_**Answer**_: yes.

27. what is the importance of full pathways when working with base pathways?

28. what are the different pathway databases and how do they differ while defining
pathway boundaries?

29. explain methane metabolism and it's significance in metabolism of living cell?

30. what is linear sub-pathway?

31. what are called as pathway variants?

32. How, sometimes, multiple routes for achieving the same goal are found even within the same organism?

33. as which source is salicylate used by multiple organisms? ans: carbon, energy

34. how are pathway variants treated in MetaCyc?

35. what is a metabolic field?

36. what is a gram negative bacteria?

_**Answer**_  Bacteria are traditionally divided into the two groups: gram-positive and gram-negative, based on their Gram stain retention. These groups are often thought of as lineages, with gram-negative bacteria more closely related to one another than to gram-positive bacteria. While this is often true, the classification system breaks down in some cases. A given bacteria's Gram stain result, bacterial membrane organization, and lineage groupings do not always match up. As such, the Gram stain cannot be reliably used to assess familial relationships of bacteria. That said, Gram staining does often give reliable information about the composition of the cell membrane, distinguishing between the presence or absence of an outer lipid membrane. To learn more read https://en.wikipedia.org/wiki/Gram-negative_bacteria


37. what is the concept of conspecific pathways and chimeric pathways?

_**Answer**_ Conspecific pathways which seem to appear only in specific taxonomic group, whereas chimeric pathways needs reactions that are known to occur on at least two different taxonomic groups/range.

39. why curators of the MetaCyc pathway database need to continually grapple with the definitions
and classifications of metabolic pathway?

40. is it possible that multiple organisms contribute to the production of a single product like sugar?

41. how pathway tools software generate organism-specific pathway/genome database?

42. why chimeric pathways are excluded from the prediction process?

43. how to construct conspecific versions of the chimeric pathways?

44. what are called as 'engineered pathways'?

45. why engineered **pathways too are **excluded from the pathway prediction process as well?

46. why is it so that a major focus of the biocyc project is to provide high-quality predictions
of what subset of well-curated pathways in MetaCyc are likely to exist in a target species chosen
from any kingdom of life, based primarily on its complete genomic sequence, using pathologic tool?

47. how to detect presence of the enzymes of the pathway in an organism?

47. how do we know that a gene that encodes a particular enzyme is an expressed one?

48. 80% of the enzymes of a pathway must be present in order to predict that the pathway is present
in the organism. why not 100% ? is arbitrary threshold a good idea?

49. what is called aerobic organism?

_**Answer**_ An organism needs oxygen to survive.


50. what is the taxonomic range?

_**Answer**_ The range of taxonomy of organisms considered in the context of the study. For more information about taxonomy please see the NCBI Taxonomy Project https://www.ncbi.nlm.nih.gov/books/NBK21100/

51. what is meant by "For many of the pathways, it is possible to define which taxa are likely
to possess them."

52. why is the taxonomic range not curated for 'engineered pathways'?

53. why is it so that many pathways require unique enzymes that do not participate in other pathways?

54. reactions catalyzed by these enzymes called as 'key reactions' in MetaCyc.

55. why most of the pathway name ends with the word 'cycle'?

56. what is a pathogen and what is its role?

57. PathoLogic program uses a complex algorithm that employs more than 16 different heuristic
rules to override negative taxonomic range data. what are those rules?

58. even if an organism contains all the genes necessary for a pathway, differential regulation
of these genes may prevent them from being expressed at the same time. what does differential
regulation mean here?

59. what do these ontology categories do?
a. biosynthesis
b. degradation/utilization/assimilation
c. generation of precursor metabolites and energy
d. detoxification
e. activation/inactivation/inter-conversion
f. metabolic clusters

60. what is cellular overview tool?

61. what are these terms mean: transcriptomic, proteomic, metabolomic, fluxomic ?

62. what is PGDB registry?

63. how to use the pathway tool in desktop?

64. what is a metabolite tracer tool? how it helps researchers to see the connections between pathways?

65. what is metaflux tool?

66. what is flux balance analysis model?

67. explain what is meant by "densely interconnected web of metabolites, enzymes, and reactions that exist in an organism"?

68. List all the tools that the s/w offers for the pathway analysis?

69. Hands on: Pathway analysis in desktop.

70. with how much probability, does enzyme from genes ensure a metabolic reaction involving itself? what if, the metabolites are absent in the cell and only enzymes present?

71. What are the two phases of the PathoLogic algorithm? what each phase do?

72. what are the two fields that MetaCyc contains, which significantly increases the predictive accuracy of the PathoLogic?

_**Answer:**_ The two fields in MetaCyc that increases the predictive accuracy of the PathoLogic are:
i) expected taxonomic range of each pathway
ii) List of key reactions of pathways

73. "Pathways are recognized based on the enzymes present in the genome." is there any alternative way to recognize pathways in a organism? if yes, what is it?
