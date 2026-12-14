# NaN propagation
Standard methods for detecting floating-point exceptions and errors rely on exception
trapping or status flags. These methods make it difficult for a program to identify the
individual instruction that caused an exception. This complicates reliable exception handling
and is often an obstacle to optimization, parallel execution, and out-of-order execution.

A proposed alternative is to associate diagnostic status information with individual
computational results and propagate it along the same data paths as normal results. This
ensures that independent calculations done in parallel or out of order do not interfere with
each other during exception handling.

The document [nan_propagation.pdf](nan_propagation.pdf) examines the advantages and limitations of such an approach. In particular,
it proposes a detailed coding scheme for representing floating-point exceptions and other
error conditions in NaN payloads that can propagate through a sequence of calculations.

This repository is intended for defining and developing a standard coding scheme for representing floating-point exception and error status in propagating NaN payloads.
