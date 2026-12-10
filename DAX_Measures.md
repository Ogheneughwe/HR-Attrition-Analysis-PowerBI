# DAX measures: HR Attrition Dashboard

All measures live in the `KPIs` table of `HR_Attrition_Dashboard.pbix`. They run on the `HR data` table (1,470 employees).

## Measures (4)

### EMPs No
Number of distinct employees.

```dax
DISTINCTCOUNT('HR data'[emp no])
```

### Active EMPs
Employees who did not leave (Attrition = No).

```dax
CALCULATE([EMPs No],'HR data'[Attrition]= "No")
```

### Attrition
Employees who left (Attrition = Yes).

```dax
CALCULATE([EMPs No],'HR data'[Attrition]= "Yes")
```

### Attrition rate
Leavers as a share of all employees; returns 0 if there are no employees.

```dax
DIVIDE([Attrition],[EMPs No],0)
```

