# Current Status of Code Review in Scientific Software

A 2022 empirical study by Eisty and Carver – one of the first to systematically examine code review in research software 
teams – found that [while many research groups do review code, they often lack a formal process or sufficient qualified 
reviewers](https://arxiv.org/abs/2109.10971#:~:text=code%20review%20practices%2C%20difficulties%20they,will%20be%20easier%20to%20maintain)
In their interviews and surveys with 84 scientific developers, most reported performing code reviews in some fashion, 
without clear guidelines or roles

# Common Code Review Methodologies in Research
Pull request reviews. The most prevalent mechanism for code review in scientific projects (especially open-source ones) is
the pull request workflow. Researchers using platforms like GitHub, GitLab,  often conduct lightweight peer reviews when a 
contributor submits a code [change](https://bssw.io/blog_posts/recommendations-for-peer-code-review-in-research-software-development#:~:text=Overall%2C%20research%20software%20developers%20typically,quality%20software) . It allows reviewers to see incremental changes and automated test results, making the 
review both efficient and focused on scientific correctness and coding style. [Eisty et al](https://arxiv.org/abs/2109.10971#:~:text=code%20review%20practices%2C%20difficulties%20they,will%20be%20easier%20to%20maintain). found that a majority of research 
developers initiate code reviews through pull requests on such repositories

Formal code inspections. In contrast to quick PR reviews, some scientific teams adopt more formal, inspection-style reviews 
for critical code. Formal reviews involve a systematic, step-by-step examination of code often using checklists, multiple 
reviewers, and possibly meetings to walk through the code’s logic. 

Pair programming and informal peer review. Another collaborative approach is pair programming – two developers working 
together on code in real time. While not always labeled “code review,” pair programming inherently provides continuous mutual 
checking and knowledge exchange.[Wilson et al. (2014)](https://carpentries.org/blog/2014/01/best-practices-has-been-published/#:~:text=8.%20Collaborate.%201.%20Use%20pre,Use%20an%20issue%20tracking%20tool) list “Use pre-merge code reviews and pair programming when bringing someone 
new up to speed or facing particularly difficult problems” as key recommendations for scientific teams 

# Challenges Unique to Scientific Code Review

Reproducibility and scientific validity. In scientific computing, reviewers must not only look for bugs and style issues, 
but also verify that the code correctly implements the scientific methodology and produces reproducible results. This adds 
layers of complexity. Reviewers need domain knowledge to judge if the code’s approach is scientifically sound. One study 
notes that [having both science-domain expertise and coding expertise in reviewers is often difficult, yet crucial](https://bssw.io/blog_posts/recommendations-for-peer-code-review-in-research-software-development#:~:text=problem%20identification,part%20in%20the%20review%20process)

Performance vs. readability trade-offs. Scientific codes (e.g. large simulations, data-heavy analyses) often prioritize 
performance and numerical accuracy. Developers may use low-level languages, complex optimizations, or non-intuitive algorithms 
for speed. While effective, such code can be hard to read and review. 

Lack of software engineering training. Unlike professional software engineers, many scientists are self-taught programmers. 
They may not be familiar with best practices like unit testing, documentation standards, or code review itself. This skills 
gap is widely noted:
“[Most scientific software is developed by scientists who rarely possess software 
engineering skills](https://bssw.io/blog_posts/a-community-of-practice-around-peer-review-for-long-term-research-software-sustainability#:~:text=2014%29)”



# Tools and Frameworks Supporting Code Review

Modern version control and collaboration platforms have been fundamental in enabling code review for scientific software. 
GitHub is by far the most cited platform – it provides an integrated pull request review system that many research groups 
leverage. Scientists can host code openly on GitHub (or GitLab, Bitbucket) and invite collaborators or an open community to
review contributions. 

Continuous integration (CI) and automated code analysis tools also support the review process. By setting up CI (via 
GitHub Actions, Travis CI, etc.), teams ensure that every code change is automatically tested on a clean environment – 
this catches bugs early and provides confidence to reviewers that the code at least runs and passes basic tests. Linters 
and static analysis (like Pylint for Python) can automatically check code style and flag common errors, 
offloading some burden from human reviewers 