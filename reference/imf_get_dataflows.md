# Get dataflow definitions for aLL available IMF datasets

Retrieves and returns all available dataflow definitions from the SDMX
dataflow endpoint.

## Usage

``` r
imf_get_dataflows(progress = FALSE, max_tries = 10L, cache = TRUE)
```

## Arguments

- progress:

  Logical; whether to show progress.

- max_tries:

  Integer; maximum retry attempts.

- cache:

  Logical; whether to cache the request.

## Value

tibble::tibble( id = character(), \# e.g., "MFS_IR", "SPE", etc. name =
character(), \# English name description = character(), \# English
description version = character(), \# e.g., "8.0.1" structure =
character(), \# DSD reference last_updated = character() \# from
annotations )

## Examples

``` r
# \donttest{
if (curl::has_internet()) {
  imf_get_dataflows()
}
#> # A tibble: 237 × 6
#>    id                       name         description version agency last_updated
#>    <chr>                    <chr>        <chr>       <chr>   <chr>  <chr>       
#>  1 MFS_FMP                  Monetary an… The Moneta… 3.0.0   IMF.S… 2025-11-27T…
#>  2 AFRREO_2026_APR_VINTAGE  Sub-Saharan… Sub-Sahara… 1.0.0   IMF.A… 2026-10-07T…
#>  3 QNEA_2026_FEB_VINTAGE    National Ec… National E… 1.0.0   IMF.S… 2026-03-04T…
#>  4 GFS_SOEF                 GFS Stateme… The Govern… 11.0.0  IMF.S… 2025-06-06T…
#>  5 QNEA_2026_APR_VINTAGE    National Ec… National E… 1.0.0   IMF.S… 2026-04-27T…
#>  6 ANEA_2026_APR_VINTAGE    National Ec… National E… 1.0.0   IMF.S… 2026-04-27T…
#>  7 QGFS_2026_JAN_VINTAGE    Quarterly G… Quarterly … 1.0.0   IMF.S… 2026-02-10T…
#>  8 GS_HEALTH                Gender Stat… Gender-dis… 5.0.0   IMF.S… 2025-10-08T…
#>  9 GDD                      Global Debt… The Global… 2.0.0   IMF.F… 2025-04-16T…
#> 10 CPI_WCA_2026_JAN_VINTAGE Consumer Pr… Consumer P… 1.0.0   IMF.S… 2026-02-05T…
#> # ℹ 227 more rows
# }
```
