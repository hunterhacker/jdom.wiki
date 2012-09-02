The Verifier code in JDOM is critical code for the performance of JDOM, especially during parsing. It makes sense to ensure this code is as fast as possible.

A number of attempts have been made in the past to improve the performance of this code, but the general issues are as follows:

1. The code is currently quite readable... even though it is full of 'magic' number constants.
2. Almost all performance improvements come at the cost of carrying a memory overhead.
3. "If it ain't broke...."

"Canadian Wilf" has made the latest attempts to improve the performance, and combining some of his ideas with others presented in the past, it makes sense to take another stab at improving Verifier performance.

# Current Performance Problems

There are two basic issues with the current verifier:

1. The verifier is slower to verify some characters than others.
2. Even in 'best case' conditions, the current verifier could be improved with a different algorithm

The current Verifier suffers from unscalable performance. For some characters it takes longer to verify than other characters. The current verifier uses 'seive' logic, waiting for the character to fall through the seive, and thus some characters take longer than others. The way the code is designed it happens that the 'large' characters are slower than the small characters. Thus, documents with worst-case characters in the upper reaches of the unicode character specification are slower to parse than simple ascii documents.

Because the unicode characters associated with the 'East Asian' languages (Chinese, Korean, and Japanese) are in the upper ranges, these languages are much slower to process than other languages.

# Improvement Goals

First, create a current benchmark. This requires some consistency to get right, so it should all be done on a single machine, with a consistent test.

A test has been built which supplies a number of 'typical' values to the verifier, and it tests the time it takes to verify these values.

You can download the [test data here](https://github.com/downloads/hunterhacker/jdom/resources.zip).

The baseline test results (on my computer) are:

    Validating took: att=87.028ms emt=105.009ms char=305.780558ms
    Validating took: att=86.347ms emt=111.598ms char=293.074ms mem=80.711KB

Initial test with a 'BytePerChar' test:

    Validating took: att=32.758ms emt=38.448ms char=220.722ms mem=144.875KB

Edited core Verifier.java class to use statically-initialized flags, and to use masks internally.

    Validating took: att=32.072ms emt=38.560ms char=218.680ms mem=144.961KB

'Inlined' isXMLCharacter call from checkCharacterData()

    Validating took: att=32.160ms emt=36.086ms char=215.161ms mem=144.875KB

After a reboot....

    Validating took: att=31.517ms emt=37.873ms char=216.025ms mem=145.047KB

Running with Java7 update 7 instead of update 6....

    Validating took: att=30.621ms emt=36.550ms char=203.170ms mem=144.875KB