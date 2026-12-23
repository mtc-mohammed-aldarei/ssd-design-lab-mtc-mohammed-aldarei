# UML Validation and Consistency Checklist

## Syntax check
- [x] PlantUML source renders without syntax errors.
- [x] Use-case arrows and class associations use the intended UML relationship types.

## Naming consistency
- [x] `Student` appears in both the use-case narrative and the class diagram.
- [x] `Course` appears in both the use-case narrative and the class diagram.
- [x] The `Student` to `Course` association includes multiplicities (`1..*`).

## Traceability
- [x] “Register Course” maps to `Student.registerCourse(course)` and the `Student`-`Course` association.
- [x] “Check Prerequisite” maps to `Course.checkPrerequisites(student)`.
