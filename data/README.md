# Data

Place the NASA CMAPSS dataset files here.

## Required files

Download from: https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

Place in `CMAPSS_dataset/CMaps/`:

```
data/
└── CMAPSS_dataset/
    └── CMaps/
        ├── train_FD001.txt
        ├── train_FD002.txt
        ├── train_FD003.txt
        ├── train_FD004.txt
        ├── test_FD001.txt
        ├── test_FD002.txt
        ├── test_FD003.txt
        ├── test_FD004.txt
        ├── RUL_FD001.txt
        ├── RUL_FD002.txt
        ├── RUL_FD003.txt
        └── RUL_FD004.txt
```

## Dataset description

| Sub-dataset | Operating conditions | Fault modes | Train engines | Test engines |
|-------------|---------------------|-------------|---------------|--------------|
| FD001 | 1 | 1 | 100 | 100 |
| FD002 | 6 | 1 | 260 | 259 |
| FD003 | 1 | 2 | 100 | 100 |
| FD004 | 6 | 2 | 249 | 248 |

The raw data files are NOT included in this repository due to size.
