RESTRICTED NODE — WRITEUP

Challenge: Restricted Node
Category: Miscellaneous / Jail

1. INITIAL RECONNAISSANCE

The player is given a TCP service and must submit programs line by line. A period (.) terminates a program submission; quit disconnects. The service executes the submitted program in a restricted interpreter and reports whether the output meets the round's verifier.

Connect using the supplied host and port:

    nc HOST PORT

The service banner and prompt provide the interaction format. Begin with small experiments rather than assuming this is Python or a conventional shell jail.

2. IDENTIFY THE LANGUAGE

Test a small output program:

    65>o
    .

This outputs the character represented by numeric value 65 (ASCII 'A'). The syntax is characteristic of Kipple: values are manipulated on named stacks, and `>` transfers a value from one stack to another. This is not a conventional shell or Python sandbox.

A second useful experiment is:

    2>a
    3>b
    a+b
    a>o
    .

The arithmetic and stack operations confirm the stack-oriented execution model. Kipple's `+` operation duplicates/adds according to the language's stack semantics, and stack transfer operations consume and produce values. The language also supports parenthesized loops, conditional stack behavior, and an input stack named `i`.

3. UNDERSTAND THE INPUT RESTRICTION

The hidden round input is made available on stack `i`. The jail attempts to prevent direct access to that stack by rejecting raw submission text containing selected input-stack/operator patterns.

Test a direct input-to-output transfer:

    i>o
    .

It is rejected. Other direct syntactic forms are rejected as well, including input-stack tests and loop forms that mention `i` directly.

4. BYPASS THE TEXT FILTER

The filter operates on the raw text, while the interpreter's tokenizer treats whitespace as insignificant between tokens. These two layers therefore disagree about what constitutes an instruction.

Insert whitespace between the input stack name and transfer operator:

    i >o
    .

The raw filter no longer sees the prohibited adjacent character sequence, but the interpreter still tokenizes this as an input-stack transfer. The program executes and reads a value from `i`.

This is a filter/tokenizer mismatch: the restriction is enforced by a textual pattern check, not by validating the parsed instruction sequence. The bypass establishes input access, but it does not itself satisfy the verifier.

5. DUMP A ROUND'S INPUT AND OBSERVE THE CHECKER

A parenthesized loop can repeatedly transfer values from the input stack to an output stack. With the filter bypass applied inside the loop, a raw-input dump can be performed using the whitespace-separated form. The exact spacing matters because both the `i>` adjacency and the `(i` loop-header adjacency are checked in the raw submission.

A dump program is useful for examining one round's input, but a dump alone is not the solution: each round uses a fresh secret, and the verifier expects a computed decimal checksum rather than the raw bytes.

When an executed program is rejected, the server also prints an `[expected: N]` value. This is an observable checker oracle: it reveals the target integer for the round that has just been executed. The dumped input and expected target can be paired for analysis. Be careful about byte ordering: a simple loop dump reflects the preload/pop-order relationship described in the verifier, so reverse the dumped byte sequence as appropriate before matching it to the verifier's defined input order.

The challenge package includes six example input/target pairs in `challenge/files/verification_log.txt`. These are useful as initial sanity checks, but six equations do not uniquely determine the full unknown linear model.

6. REVERSE THE CHECKSUM

The implementation's verifier defines a computation over 16 bytes. Players are not given its formula in the player-facing artifacts; it can be reconstructed from input/target pairs collected from the oracle.

The linear portion has the form:

    target = seed + w[0]*b[0] + w[1]*b[1] + ... + w[15]*b[15]

Here, b[k] is the byte in the verifier's input order and w[k] is an unknown fixed weight. There are 17 linear unknowns: the seed and 16 weights. Collecting sufficiently many independent input/target pairs gives an ordinary linear system. It can be solved using Gaussian elimination, a spreadsheet, or a numerical linear-algebra tool. Use more observations than unknowns to cross-check the solution rather than relying on a single minimally determined fit.

Some observed targets do not fit the recovered linear model. Compare those residuals across observations. The discrepancy is consistent across affected rounds and corresponds to a conditional bonus associated with the final byte being zero. This identifies a separate conditional term rather than an additional ordinary linear coefficient.

The verifier's exact computation, as confirmed by source inspection, is:

    seed = 91537
    weights = (3, 1, 4, 2, 4, 1, 3, 2, 1, 4, 2, 3, 4, 1, 2, 3)
    total = seed + sum(weights[k] * byte[k] for k in range(16))
    if byte[15] == 0:
        total += 500

The expected output is the decimal ASCII representation of this total, with no leading zeroes.

7. IMPLEMENT THE COMPUTATION IN KIPPLE

Kipple has no multiplication instruction, so a byte's small fixed weight is implemented through repeated addition. The program transfers each byte from `i` to a working stack, preserves copies as needed, and adds the required number of copies to a running accumulator.

The intended implementation uses the `w+0` idiom to duplicate a working value, then repeated `r+w` operations to fold copies into accumulator stack `r`. This makes a weight of 1, 2, 3, or 4 possible without a multiplication operator.

The final byte needs a spare copy for the conditional. The program tests whether that byte is zero using stack emptiness and conditional loop behavior. It constructs a flag stack that remains non-empty exactly when the final byte is zero; only in that case is 500 added to the running accumulator.

Finally, Kipple's `>@` conversion places decimal digits onto the digit stack, and a loop drains those digits to output stack `o`. The resulting output is the decimal checksum required by the verifier.

The tested reference program is 89 instructions and is included in the challenge's author materials as `author/files/solution.kipple`. It is reproduced here for reference:

    91537>r
    i >w
    w+0
    w+0
    r+w
    r+w
    r+w
    i >w
    r+w
    i >w
    w+0
    w+0
    w+0
    r+w
    r+w
    r+w
    r+w
    i >w
    w+0
    r+w
    r+w
    i >w
    w+0
    w+0
    w+0
    r+w
    r+w
    r+w
    r+w
    i >w
    r+w
    i >w
    w+0
    w+0
    r+w
    r+w
    r+w
    i >w
    w+0
    r+w
    r+w
    i >w
    r+w
    i >w
    w+0
    w+0
    w+0
    r+w
    r+w
    r+w
    r+w
    i >w
    w+0
    r+w
    r+w
    i >w
    w+0
    w+0
    r+w
    r+w
    r+w
    i >w
    w+0
    w+0
    w+0
    r+w
    r+w
    r+w
    r+w
    i >w
    r+w
    i >w
    w+0
    r+w
    r+w
    i >w
    w+0
    w+0
    w+0
    r+w
    r+w
    r+w
    s<w
    s?
    1>p
    (s s>t p-1 p?)
    (p r+500 p>t)
    r>@
    (@>o)

Submit the program, followed by a line containing `.` to execute it. In the intended solve, the program calculates the checksum for the fresh input supplied to that round rather than relying on a previously dumped secret.

8. FLAG RETRIEVAL

On a correctly computed output, the service reports `[accepted]` and displays the configured flag. The reference solver in `author/solve.py` automates the interaction, verifies the filter behavior, submits the checksum program, and parses the accepted response.

For an instance with the flag correctly configured, the successful response includes a line of the form:

    [accepted]
    flag: L3m0n{...}

The package inspected for this writeup currently contains the placeholder flag configuration. The supplied flag `L3m0n{fefb44d12d500c0a17900b9ff6eec6a8}` was not present in that package and could not be independently verified against it during this inspection.

FLAG

    L3m0n{fefb44d12d500c0a17900b9ff6eec6a8}

Verification status: this value was supplied by the challenge author in the conversation. It was not recovered from the inspected package or verified against a running instance in this inspection.
