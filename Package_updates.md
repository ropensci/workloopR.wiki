Steps for Vikram/Shree to take each time we update the package

### Must run after every change:
* Update Version in DESCRIPTION
* `spelling::spell_check_package()`
* `install()` package and restart R
* `devtools::check()`
* `goodpractice::gp()`
* `codemetar::write_codemeta()`
* `R CMD Rd2pdf X:/Dropbox/workloopR/workloopr`
* `pkgdown::build_site()`

### OPTIONAL:
* `rhub::check_on_macos()`
* `rhub::check_for_cran()`
