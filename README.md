# FiBu confirmation bridge

Static, account-independent bridge for the internal payment-run confirmation link.

It contains no invoice, bank-account, email, or authentication data. The page validates the batch and one-time token supplied in the URL and forwards the confirmation to the deployed Apps Script endpoint without Google account cookies.
