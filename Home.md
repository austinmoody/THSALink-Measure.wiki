# THSALink-Measure

This is a rough project to provide a spot to develop CQL for [THSALink](https://github.com/AudaciousInquiry/THSAlink).  It was modeled on https://github.com/cqframework/cqf-ccc which you should definitely check out for more general information.

## Getting Setup

When you first grab this repository there is a command you need to run to download necessary tools.

### _updateCQFTooling

```
~/Dev/THSALink-Measure/_updateCQFTooling.sh                                                                                                   
https://oss.sonatype.org/service/local/artifact/maven/redirect?r=releases&g=org.opencds.cqf&a=tooling-cli&v=2.4.0
IG Tooling NOT FOUND in input-cache or parent folder...
Will place tooling jar here: ./input-cache/tooling-cli-2.4.0.jar
Ok? [Y/N]Y
Downloading most recent tooling to Input Cache - it's ~110 MB, so this may take a bit
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   178  100   178    0     0   1431      0 --:--:-- --:--:-- --:--:--  1508
100  116M  100  116M    0     0  8574k      0  0:00:13  0:00:13 --:--:-- 8072k
Download complete.
```

## Editing CQL

The main THSAMeasure can be found at input/cql/THSAMeasure.cql

Right now it depends on FHIRHelpers, MATGlobalCommonFunctionsFHIR4 and SupplementalDataElementsFHIR4 which are also located in the cql directory.

### Visual Studio Code Plugin

You can easily execute the CQL by opening this project and installing the CQL Plugin from https://marketplace.visualstudio.com/items?itemName=cqframework.cql.

## Building Bundles

After changes to the Measure, from the command line run _refresh.sh which will build the Bundle that you can use to load on your CQF Ruler.

The full Bundle of THSAMeasure and all supporting Measures and ValueSets will be in a file /bundles/measure/THSAMeasure/THSAMeasure-bundle.json

## Other

There are other things that can happen using this project, creating documentation, publishing, etc... that I have not tapped into yet.