[<div align="center" name="logo" style="position:absolute;top:0;right:0;margin:20px 20px 0 0"><img src="https://github.com/PovertyAction/ipacheckscto/blob/master/images/IPA-Africa-CMYK.png" height="150" style="background-color:transparent" ></div>](https://www.poverty-action.org/)

# Overview

The IPA Data Cleaning Package is a Stata package developed by Innovations for Poverty Action (IPA) to streamline the process of cleaning and validating survey data. This package includes a suite of commands designed to handle common data cleaning tasks efficiently.


# Software Requirements

Some of the commands in the ```ipaclean``` program are heavily dependent on Stata’s data frames. Unfortunately, Stata data frames are only available in Stata 17 or later. Consequently, ```ipaclean``` requires that the user has Stata 17.0 or later installed on their machine prior to running ipaclean. IPA employees with older versions of Stata should contact IT for access to a newer version.

# Installation
To install the package, use the following command in Stata:

net install ipaclean, all replace from("https://raw.githubusercontent.com/PovertyAction/ipaclean/main")

# Features
The package includes several key commands:

ipaappend: Safely append datasets.
ipamergerepeats: Safely merge datasets
ipaodksplit: Split select_multiple responses into dummy variables.
ipaodkmergerepeats: Reshape and merge ODK/SurveyCTO repeat groups in wide format.
ipacompare: Compare data from multiple rounds of surveys.
ipacodebook: Export nicely formatted codebooks to Excel.
