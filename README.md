# TinyML Guardian

**Status: Engineering thesis / prototype in development**

## Motivation

Explore whether motor current measurements and lightweight machine learning can support fault monitoring for stepper motors, particularly jamming and missed-step conditions.

## Proposed test bench

| Motor | Planned operating condition |
| --- | --- |
| Motor 1 | Healthy reference motor |
| Motor 2 | Controlled jamming with a mechanical stop |
| Motor 3 | Step loss induced through adjustable friction |

Planned current sensing uses INA219 modules. The design explores independent motor monitoring and controlled fault injection for collecting labeled data.

## Planned workflow

1. Establish a current-sensing baseline under normal operating conditions.
2. Collect labeled measurements under controlled test conditions.
3. Extract and evaluate informative features.
4. Assess a lightweight classification model for embedded deployment.
5. Evaluate detection accuracy, false positives and limitations against an independently verified reference.

Motor current alone may not uniquely identify missed steps; independent motion verification and controlled testing are important before drawing conclusions.

## Repository status

An ongoing design and research project, not a validated fault detector. No model accuracy, experimental results or completed hardware functionality is claimed. Thesis drafts, supervisor materials and project source files remain unpublished.

[Back to engineering portfolio](https://github.com/kbasheen-png)
