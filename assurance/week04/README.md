# Lab 4: Prove the Denial

CPS 5981 01, Week 04

**Fork:** https://github.com/Brago475/DevSecOps-Intro_Brago
**Visibility:** Public
**Collaborators:** none
**Declared AI use:** Used AI to help plan the steps, write the commands for turning on audit logging, and draft the supporting files. I ran every command in the Killercoda cluster and on the lab host myself, wrote the prediction before the attempt, and the refusal and audit log line are pasted exactly as the system printed them.

## How this lab was done

This lab was completed solo. The denial was tested in a Killercoda Kubernetes playground
(Kubernetes v1.37.1). The playground had no audit log by default, so API server audit logging was
turned on before the attempt, which is how the audit log line for the refusal was captured. The
peer blast-radius swap could not be run without another team. The two blast-radius questions were
asked by the author instead, and those findings are marked as self-found in the identity matrix.

## Files

| File | Contents |
| --- | --- |
| `denied-action.md` | Prediction, can-i result, verbatim refusal, matching audit log line, and the allowed action re-run |
| `identity-matrix.md` | Six identities (four non-human) with owner, credential and reach, plus self-found blast-radius findings |
| `break-glass.md` | The four fields, the one-hour token procedure, and its findings |