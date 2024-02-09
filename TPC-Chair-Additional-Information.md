# Reports

Chairs can access different reports in _Events I'm Chairing > Administrate Event > Submissions_:

* **Show all submissions**: List of all submissions. Can be exported in HTML;
* **Export BibTeX list**: Generates a BibTeX of the event with all information registered in the submissions;
* **Download files**: Allows downloading all files of all submissions in a .zip file, filtered by track and trackfile.

# Reviewer Assignment Suggestions

### Notation

* _p_: number of papers
* _t_: number of TPC members
* _r_: number of reviews required for each paper
* _PT(x)_: list of keywords of the x'th paper
* _TT(y)_: list of topics of interest of the y'th TPC member.
* _nTT(y)_: list of topics of not interest of the y'th TPC member.
* _W(x,y)_: weight of the y'th TPC member related to the x'th paper

### Functions

The function W(x,y) is given by:

TT'(x,y) - nTT'(x,y)

where TT'(x,y) is the number of topics that belong to both PT(x) and TT(y) and nTT'(x,y) is the number of topics that belong to both PT(x) and nTT(y)
 
For example, if PT(x)={'a','k','t','z'}, TT(y)={'a','t'}, and nTT(y)={'k'}, then W(x,y) = TT'(x,y) - nTT'(x,y) = 2 - 1 =  1

### Algorithm

1. First, the algorithm creates a matrix whose columns are composed by TPC members, and rows are composed by papers. Each cell is filled with the W function calculating the weight for each TPC member related to each paper.

2. Then, the assigning process begins based on two values: mMin and mMax

* mMin = (int) p*r/t

* mMax = (mMin != p*r/t) ? (mMin + 1) : mMin

3. The first assignment step will look for papers/reviewers with the highest weight, since that: (a) the reviewer (TPC member) had bidden/claimed the paper, and (b) the paper is not yet assigned to the reviewer, and (c) the reviewer is not one of the paper's authors, and (d) the reviewer is not in the conflict list of any of the paper's authors, and (e) the reviewer is not reviewing more than mMin papers.

4. The second step is identical to the first one, except that the (e) condition checks if the reviewer is not reviewing more than mMax papers, instead of mMin.

5. The third step is identical to the first one, expect that it does not have the (a) condition, i.e. it is based only on the reviewer topics of interests, not considering the reviewer bids/claims.

6. The fourth and final step is identical to the third one, except that the (e) condition checks if the reviewer is not reviewing more the mMax papers, instead of mMin.
