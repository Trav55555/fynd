| Tree | Query | One thread: fynd (ms) | fd (ms) | find (ms) | fynd vs fd | Default threads: fynd (ms) | fd (ms) | find (ms) | fynd vs fd |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| wide: 20,000 files, 1 dir | all files | 10.93 | 25.57 | 19.58 | 2.34× faster | 10.80 | 16.65 | 19.63 | 1.54× faster |
| wide: 20,000 files, 1 dir | name has 'needle' (1,819) | 10.65 | 21.45 | 18.57 | 2.01× faster | 10.73 | 15.68 | 19.02 | 1.46× faster |
| deep: 768 files, 97 dirs | all files | 4.18 | 6.54 | 4.36 | 1.56× faster | 5.43 | 7.70 | 4.36 | 1.42× faster |
| deep: 768 files, 97 dirs | name has 'needle' (96) | 3.94 | 4.71 | 4.12 | 1.20× faster | 5.24 | 6.10 | 4.16 | 1.16× faster |
| mixed: 1,452 files, 364 dirs | all files | 5.28 | 7.15 | 7.23 | 1.36× faster | 3.48 | 5.63 | 7.29 | 1.62× faster |
| mixed: 1,452 files, 364 dirs | name has 'needle' (242) | 5.10 | 6.58 | 7.07 | 1.29× faster | 3.42 | 5.62 | 7.13 | 1.64× faster |

Median wall time of 21 warm runs, process startup included. fynd at 8f4b8c4; fdfind 9.0.0; find (GNU findutils) 4.9.0. One thread: fynd -j1, fd --threads 1. Default threads: no thread option, so fynd uses the online CPU count and fd its own automatic count. GitHub-hosted ubuntu-24.04 runner, 4 CPUs, AMD EPYC 7763 64-Core Processor. Shared CI runners are noisy: compare ratios, not absolute times.
