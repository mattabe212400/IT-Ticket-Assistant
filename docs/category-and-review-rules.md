\# Category and Human-Review Rules — Version 1



\## General decision rule

Classify the problem described in the question, based on the evidence the author provides. Do not assume a root cause from a broad symptom. Select exactly one outcome.



If the question clearly describes one primary issue, assign its category. If the evidence does not support a reliable choice, assign review.



| Category | Destination | Include | Do not assume |

|---|---|---|---|

| account\_access | Identity Support | Locked account, password reset, sign-in failure explicitly tied to credentials, MFA or verification, account permissions | That every failure to open an app is an account issue |

| software | Application Support | An application crashes, freezes, fails to install or update, or produces an application-specific error | That every printer problem is a software issue |

| network\_connectivity | Network Support | Wi-Fi, Ethernet, internet, or VPN connection fails; evidence points to a connection or network configuration | That every inaccessible website proves a network problem |

| hardware | Device Support | Physical damage or clear evidence that a device or component fails | That a device-related symptom proves physical damage |

| review | Human Review | Insufficient detail, competing plausible categories, multiple independent issues, or a request outside these four categories | A technical cause that the question never establishes |



\## Tie-breaking rules



1\. \*\*Use explicit evidence over a generic symptom.\*\* “The screen is cracked after a fall” supports hardware. “The screen is blank” alone may need review.

2\. \*\*Do not classify by product name alone.\*\* A question mentioning a printer, laptop, Outlook, or Windows could describe different types of problems.

3\. \*\*One clear primary issue wins.\*\* Background details about other working devices or applications can help isolate the issue; they are not automatically separate problems.

4\. \*\*Multiple independent issues go to review.\*\* If the author asks for help with an unrelated account problem and broken keyboard in one request, a person should separate them.

5\. \*\*Negated possibilities are not evidence of a cause.\*\* “I have not checked the Wi-Fi” does not establish a network issue.

6\. \*\*Questions outside the four categories go to review.\*\* Do not force product advice, billing questions, or general how-to requests into an IT support team.



\## Review flag and destination

\- If category is review: review\_required = true and destination = Human Review.

\- If category is one of the other four: review\_required = false and destination = its mapped team.

\- A missing or invalid model output is a processing failure. Record it as an error; do not silently count it as a correct review decision.



\## Labeling procedure

For each collected question:

1\. Read its title and original question description.

2\. Assign one expected category using these rules.

3\. Record the expected destination and review flag.

4\. Write one sentence explaining the decision.

5\. If the question is too incomplete to understand even as a review example, exclude it and record the reason.

6\. Do not use Microsoft tags or answers as the deciding evidence for the expected label.



\## Examples

\- “I changed my password and the sign-in page says my account is locked.” → account\_access.

\- “Excel closes whenever I open any workbook, while other apps work.” → software.

\- “My laptop disconnects from Wi-Fi, but other devices remain connected.” → network\_connectivity.

\- “My laptop screen cracked when I dropped it.” → hardware.

\- “The printer does not work. Please help.” → review.

