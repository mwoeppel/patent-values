# patent-values
These data provide estimated patent values, as in our published paper, Stoffman, N., Woeppel, M., and Yavuz, M.D. 2022. Small Innovators: No Risk, No Return. Journal of Accounting and Economics. The data in our paper span 1976 through 2019. The dataset here covers 1976 through 2025 and is based on a full rematching of the data.

If you use these data, please cite our paper as the data source.

| Variable | Description                               |
| -------- | ----------------------------------------- |
| patnum   | Patent number                             |
| idate    | Issue (grant) date of patent (mm/dd/yyyy) |
| permco   | CRSP permco                               |
| xi_nom   | Patent value (nominal)                    |
| xi_cpi   | Patent value (inflation-adjusted)         | 

This dataset covers U.S. patents from 1976 through 2025 and includes only patents where we were able to match the assignee to a firm in CRSP.

We use a mix of string-matching algorithms and a lot of manual checking to link patents to firms. The manual work helps deal with things like mergers, acquisitions, asset sales, spin-offs, joint ventures, and other inconsistencies in firm names. For example, when a patent is assigned to a two-party joint venture, we match it to both firms if it’s a 50/50 split.

This is the first time since building the dataset in 2020 that I updated the matching algorithm. The new version is designed to reduce both false matches (Type I errors) and missed matches (Type II errors). I also spent significant time improving the manual matching, adding hundreds of lines of code.

If you have any data issues or questions, please contact Mike Woeppel at mwoeppel@iu.edu.

These data include patents whose assignee has been matched to a firm in CRSP.  Matches before 1976 are from KPSS*. Matches beginning 1976 are from the above-titled paper and can be found in the patent-crsp-permco-match repository. The methodology used to estimate patent values is from KPSS*.

*Kogan, L., Papanikolaou, D., Seru, A., and Stoffman, N., 2017. Technological innovation, resource allocation, and growth. Quarterly Journal of Economics, 132(2), pp. 665-712.
