---
title: "Time series classification"
weight: 4
summary: "Training and running the SAX-VSM classifier from the command line, and reading the patterns behind its decisions."
---
This module walks through classifying time series with the SAX-VSM Java implementation — from building the jar to interpreting *why* the classifier decided the way it did. The transcripts below come from the `sax-vsm` 2.1.2 release jar. The classification results match those first captured with 2.0.1; the releases since then rewrote the clustering package (2.1.0) and fixed k-means edge cases (2.1.1).

## 1. Get the code

SAX-VSM ships on Maven Central as `{{< param maven >}}`. It requires Java 21 or newer, and Maven to build it; on older Java versions the build fails and the release jar does not start (`UnsupportedClassVersionError`). The examples run from the root of [the repository]({{< param github >}}), which holds the data files. Build the self-contained jar there at the release tag, or download `sax-vsm-{{< version >}}-jar-with-dependencies.jar` from the [{{< version >}} release](https://github.com/jMotif/sax-vsm_classic/releases/tag/sax-vsm-{{< version >}}) into `target/`:

```bash
$ git clone https://github.com/jMotif/sax-vsm_classic.git
$ cd sax-vsm_classic
$ git checkout sax-vsm-{{< version >}}
$ mvn -P single -DskipTests package
...
[INFO] Building jar: .../target/sax-vsm-{{< version >}}-jar-with-dependencies.jar
```

## 2. Run the classifier

The class `net.seninp.jmotif.SAXVSMClassifier` trains on one file and evaluates on another. Data files follow the UCR format: one series per line, the class label first. The options are `-train`, `-test`, `-w`/`--window_size`, `-p`/`--word_size`, `-a`/`--alphabet_size`, `--strategy` (one of `NONE`, `EXACT`, `MINDIST`), and `--threshold`.

Here is a run on the classic [Gun/Point dataset](https://www.cs.ucr.edu/~eamonn/time_series_data/) (two classes: an actor draws a gun, or just points a finger; 50 training and 150 test series of length 150):

```text
$ java -cp "target/sax-vsm-{{< version >}}-jar-with-dependencies.jar" net.seninp.jmotif.SAXVSMClassifier \
    -train src/resources/data/Gun_Point/Gun_Point_TRAIN \
    -test src/resources/data/Gun_Point/Gun_Point_TEST \
    -w 33 -p 17 -a 15
... INFO net.seninp.jmotif.SAXVSMClassifier -- trainData classes: 2, series length: 150
... INFO net.seninp.jmotif.SAXVSMClassifier --  training class: 1 series: 24
... INFO net.seninp.jmotif.SAXVSMClassifier --  training class: 2 series: 26
... INFO net.seninp.jmotif.SAXVSMClassifier -- testData classes: 2, series length: 150
... INFO net.seninp.jmotif.SAXVSMClassifier --  test class: 1 series: 76
... INFO net.seninp.jmotif.SAXVSMClassifier --  test class: 2 series: 74
classification results: strategy EXACT, window 33, PAA 17, alphabet 15,  accuracy 0.98667,  error 0.01333
```

Two of the 150 test series are misclassified. On the three-class CBF benchmark the same command with `-w 60 -p 8 -a 6` classifies all 900 test series correctly (`accuracy 1.00, error 0.00`).

## 3. Find good parameters automatically

The discretization parameters matter, and guessing them is no fun. The jar's main class is a [DiRect (DIviding RECTangles)](https://link.springer.com/article/10.1007/BF00941892) sampler that searches the (window, PAA, alphabet) space against cross-validation error, so `java -jar` runs it directly:

```text
$ java -jar target/sax-vsm-{{< version >}}-jar-with-dependencies.jar \
    -train src/resources/data/Gun_Point/Gun_Point_TRAIN \
    -test src/resources/data/Gun_Point/Gun_Point_TEST \
    -wmin 10 -wmax 150 -pmin 5 -pmax 75 -amin 2 -amax 18 --hold_out 1 -i 3
...
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- running sampling for MINDIST strategy...
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- iteration: 0, minimal value 0.16 at 80, 40, 10
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- @0.86	126.66666666666666	40.0	10.0
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- @1.0	33.333333333333336	40.0	10.0
...
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- iteration: 3, minimal value 0.02 at 33, 17, 15
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- MAX allowed iterations num reached
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- min CV error 0.02 reached at [33, 17, 15], will use Params [windowSize=33, paaSize=17, alphabetSize=15, nThreshold=0.01, nrStrategy=MINDIST, cvError=0.02]
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- running sampling for EXACT strategy...
...
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- min CV error 0.00 reached at [80, 40, 10], [33, 17, 10], will use Params [windowSize=33, paaSize=17, alphabetSize=10, nThreshold=0.01, nrStrategy=EXACT, cvError=0.0]
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- running sampling for NONE strategy...
...
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- min CV error 0.00 reached at [80, 40, 10], [33, 17, 15], will use Params [windowSize=33, paaSize=17, alphabetSize=15, nThreshold=0.01, nrStrategy=NONE, cvError=0.0]
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- classification results: error 0.06, params: strategy MINDIST, window 33, PAA 17, alphabet 15, ( CV error 0.02)
#src/resources/data/Gun_Point/Gun_Point_TRAIN, 0.06, MINDIST, 33, 17, 15, 0.02
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- classification results: error 0.02667, params: strategy EXACT, window 33, PAA 17, alphabet 10, ( CV error 0.00)
#src/resources/data/Gun_Point/Gun_Point_TRAIN, 0.02667, EXACT, 33, 17, 10, 0.00
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- classification results: error 0.01333, params: strategy NONE, window 33, PAA 17, alphabet 15, ( CV error 0.00)
#src/resources/data/Gun_Point/Gun_Point_TRAIN, 0.01333, NONE, 33, 17, 15, 0.00
... INFO net.seninp.jmotif.direct.SAXVSMDirectSampler -- all done in # 1398 ms; that is 0d0h0m1s398ms
```

This transcript comes from sax-vsm 2.1.2 from Maven Central on Java 21.0.13.1: `sax-vsm-2.1.2.jar` and its dependencies on the classpath, run as `java -cp <classpath> net.seninp.jmotif.direct.SAXVSMDirectSampler` with the arguments above. The release fat jar holds the same classes and has this main class; run with the command above, it printed the same lines apart from the timing. Timestamps are replaced by `...`. The excerpt omits the DEBUG lines and most evaluated points. Each evaluated point is logged as `@<CV error> <window> <paa> <alphabet>`; the run finishes with the best operating point per numerosity-reduction strategy. The `-w 33 -p 17 -a 15` setting used in section 2 is exactly what the sampler lands on.

## 4. See why: the class-characteristic patterns

Interpretability is the point of SAX-VSM: every tf·idf weight belongs to a SAX word, and every SAX word maps back to a shape in the signal. The class `net.seninp.jmotif.direct.SAXVSMPatternExplorer` prints the highest-weighted words per class, the series that contain them, and their locations (its positional arguments are train file, test file, window, PAA, alphabet, strategy):

```text
$ java -cp "target/sax-vsm-{{< version >}}-jar-with-dependencies.jar" net.seninp.jmotif.direct.SAXVSMPatternExplorer \
    src/resources/data/Gun_Point/Gun_Point_TRAIN src/resources/data/Gun_Point/Gun_Point_TEST 33 17 15 EXACT
...
Class key: 1
"mmmmmmlkigedcbbbb", 0.07139109545383755
"nnnnmljhfedcccccc", 0.06855348272682622
...
Class key: 2
"aaabcfiklllllllll", 0.07584953814054989
"cccccccdgjlmnnnnn", 0.06809101915593377
...
```

The top Class 1 (gun-draw) words are long descents — the hand returning the gun to the holster — while the top Class 2 (point) words are ascents from a flat start, the bare arm lifting. The classifier's decisions can be audited by locating these subsequences in the raw series; this is the property that separates SAX-VSM from black-box time series classifiers.

The weight vectors also power other analyses — see [pattern discovery]({{< ref "/patterns" >}}) for motif and discord mining with the same underlying SAX machinery.
