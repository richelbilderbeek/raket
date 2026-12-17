# raket

![raket logo](logo.svg){ align=right width="139" }

```text
raket is not intended to be fully tested!
The experiment itself is the test
```

* [raket](https://github.com/richelbilderbeek/raket) provides the R code used by
  [1]
* [raket_werper](https://github.com/richelbilderbeek/raket_werper) provides the
  scripts used by [1]

`raket` is an R package that uses

* [PBD](https://github.com/rsetienne/PBD): to generate incipient species trees
  and sample a species tree
* [pirouette](https://github.com/richelbilderbeek/pirouette): to convert a
  species phylogeny to a posterior
* [nLTT](https://github.com/richelbilderbeek/nLTT): to compare a species tree to
  all species trees in the posterior

## Download raket locally

```text
git clone https://github.com/richelbilderbeek/raket
```

## Pipeline

See [the README in the scripts
folder](https://github.com/richelbilderbeek/raket/blob/main/scripts/README.md)

## Installation

If you use the `devtools` R package, this is easy:

```r
devtools::install_github("richelbilderbeek/raket")
```

`raket` assumes that BEAST2 is installed. To install BEAST2, from R do:

```r
beastier::install_beast2()
```

This will download and extract BEAST2 to:

OS|Full path
---|---
Linux|`~/.local/share/beast/bin/beast.jar`
Windows|`C:/Users/<username>/Local/beast/bin/beast.jar`

## FAQ

See [FAQ](https://github.com/richelbilderbeek/raket/blob/main/doc/faq.md).

## There is a feature I miss

See
[CONTRIBUTING](https://github.com/richelbilderbeek/raket/blob/main/CONTRIBUTING.md),
at `Submitting use cases`

## I want to collaborate

See
[CONTRIBUTING](https://github.com/richelbilderbeek/raket/blob/main/CONTRIBUTING.md),
at 'Submitting code'

## I think I have found a bug

See
[CONTRIBUTING](https://github.com/richelbilderbeek/raket/blob/main/CONTRIBUTING.md),
at 'Submitting bugs'

## There's something else I want to say

Sure, just add an Issue. Or send an email.

## External links

* [BEAST2 GitHub](https://github.com/CompEvol/beast2)

## References

* [1] Bilderbeek, Richel JC, and Rampal S. Etienne. "The error when inferring
  phylogenies with incipient species by a birth-death model.". First
  registration at the [Open Source Framework](https://osf.io/) on 2018-06-14.
  Second registration at the [Open Source Framework](https://osf.io/) on
  2018-09-03.

![First registration of the article](images/osf_registration_1.png)

## Links

* [Source code](https://github.com/richelbilderbeek/raket)
* [Functions](functions.md)
