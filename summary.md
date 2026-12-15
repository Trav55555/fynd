| Tree | Query | One thread: fynd (ms) | fd (ms) | find (ms) | fynd vs fd | Default threads: fynd (ms) | fd (ms) | find (ms) | fynd vs fd |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| wide: 20,000 files, 1 dir | all files | 5.66 | 20.08 | 12.82 | 3.55× faster | 5.64 | 12.43 | 13.29 | 2.20× faster |
| wide: 20,000 files, 1 dir | name has 'needle' (1,819) | 5.43 | 14.40 | 12.24 | 2.65× faster | 5.44 | 12.25 | 12.78 | 2.25× faster |
| deep: 768 files, 97 dirs | all files | 2.40 | 4.25 | 2.37 | 1.77× faster | 3.07 | 5.34 | 2.36 | 1.74× faster |
| deep: 768 files, 97 dirs | name has 'needle' (96) | 2.21 | 3.00 | 2.21 | 1.36× faster | 2.70 | 4.19 | 2.27 | 1.55× faster |
| mixed: 1,452 files, 364 dirs | all files | 2.75 | 4.80 | 3.50 | 1.74× faster | 2.30 | 4.89 | 3.53 | 2.13× faster |
| mixed: 1,452 files, 364 dirs | name has 'needle' (242) | 2.50 | 3.88 | 3.31 | 1.55× faster | 2.15 | 5.03 | 3.36 | 2.34× faster |

Median wall time of 21 warm runs, process startup included. fynd at 3c15ad1; fdfind 9.0.0; find (GNU findutils) 4.9.0. One thread: fynd -j1, fd --threads 1. Default threads: no thread option, so fynd uses the online CPU count and fd its own automatic count. GitHub-hosted ubuntu-24.04 runner, 4 CPUs, Intel(R) Xeon(R) 6975P-C. Shared CI runners are noisy: compare ratios, not absolute times.
