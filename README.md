# Binary Sum using Turing Machine
Turing machine for binary number sum. It has 32 conditions, 3 states and 3 tapes.
First tape contains the input string. Output is on the second tape. Third tape is used for remaining 1's. "c" element is used as space between two binary number.

-  **Input Alphabet:** {'0', '1', 'c'}
-  **Tape Alphabet:** {'0', '1', 'c', '#'}
-  **States:** {q0, q1, q2, q3}
-  **Start State:** {q0}
-  **Final State:** {q3}
-  **Reject States:** {q0, q1, q2}
-  **Transfer Function:** How the hell I know.
___________
## Tested inputs

| Input | Output |
|----|----|
|  1c1  |  11  |
|  c  |  <null>  |
|  c111  |  111  |
|  111c  |  111  |
|  101c101  |  1010  |
|  01c110101  |  110110  |
|  0111c11  |  1010  |
|  1101c10101001  |  10110110  |

Inputs other than from alphabet are rejected.

## Using in JFLAP
Download the JFLAP version supporting Turing Machines with multiple tapes. In simple terms, the latest version available => [jflap](https://www.jflap.org/)

Download the [binary_sum_turing.jff](https://github.com/Trencmivront/binary-sum-turing-machine/blob/main/binary_sum_turing.jff) file. Open JFLAP and from tool bar, press file, press open and select the file you downloaded. That's all. Now you can test it and improve it (if you'd like).
