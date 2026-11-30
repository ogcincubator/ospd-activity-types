# Workflow and scoring

Scoring, classification, validation and export activities used in the model-of-models and workflow examples. Workflow runs themselves are typed with the generic class `acttype:WorkflowRun` of the activity type register profile, not with a type of this family.

This family has 5 generic activity types, and one superseded type. It is a profile of the OSPD Activity Types Register block
(`ogc.register.ospd.core`) and its data resource (`data.ttl`) is uploaded to the OSPD Prez instance when the register is built.

## Activity types

- [Catalog export](https://w3id.org/ogc/ospd/activity-type/catalog-export) (`catalog-export`)
- [Composite index calculation](https://w3id.org/ogc/ospd/activity-type/index-composition) (`index-composition`)
- [Input validation](https://w3id.org/ogc/ospd/activity-type/input-validation) (`input-validation`)
- [Scoring and progress tracking](https://w3id.org/ogc/ospd/activity-type/ScoringAndProgressTracking) (`ScoringAndProgressTracking`)
- [Weighted scoring and classification](https://w3id.org/ogc/ospd/activity-type/WeightedScoringAndClassification) (`WeightedScoringAndClassification`)

## Superseded

- [Workflow run (superseded)](https://w3id.org/ogc/ospd/activity-type/workflow) (`workflow`): replaced by `acttype:WorkflowRun` (30 Nov 2026). Its former label, "Workflow", and definition described the workflow that can be run (a plan, an entity) while the type was used for its executions (activities). Type a run with `acttype:WorkflowRun`, its plan with `acttype:WorkflowPlan` and its executor with `acttype:WorkflowRunner`.
