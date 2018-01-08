# Validation module

This library deals with validations
There are several generic types of validation, which can be generically stored as rules

##Type 1: records in table A have a field that references records in table B
1a) there needs to be exactly one reference A -> B
1b) there need to be one or more reference A -> B
1c) there need to be more than one reference A -> B

Needed for type 1:
- tablename A
- reference field in A
- tablename B (optional, since this can be inferred from the tablename/reference field info - providing it is faster though)
- source query (optional, maybe this rule does not need to be valid for all records in the table; the dataset can be limited by using a query)

##Type 2: records in tables A and B have a many to many relationship which is stored in table AB.
2a) record A needs exactly one record B
2b) record A needs one or more record B
2c) record A needs more than one record B

##Type 3: like 2 a many to many, except it is stored in a list field in table A
3a) record A needs exactly one record B
3b) record A needs one or more record B
3c) record A needs more than one record B