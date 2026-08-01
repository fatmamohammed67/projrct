* Generator
   Generates abstract stimulus transactions based on test scenarios and constraints.
   Passes these high-level data packets to the Driver and Predictor for processing.
 * Driver
   Translates abstract transactions from the Generator into physical pin-level signals.
   Drives these signals into the DUT interface according to the protocol's timing rules.
 * Monitor
   Passively samples pin-level activity from the DUT interface without driving signals.
   Reconstructs the raw signals into high-level transactions and sends them to the Checker.
 * Predictor
   Processes input stimulus using a behavioral reference model to calculate expected behavior.
   Generates the exact expected output against which the actual DUT output will be evaluated.
 * Checker (Scoreboard)
   Receives actual transactions from the Monitor and expected transactions from the Predictor.
   Compares both results to verify functionality and reports any pass/fail mismatches.
