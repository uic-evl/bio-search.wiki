## On Finish

The on-finish workflow deals with the updates in the database tables after finishing a labeling session.

```mermaid
---
title: On Finish Workflow
---
graph LR;
    id4[(bl:features)]-.->id1(offboard);    
    id1(offboard)-.->id7[(bl:session)];
    id1(offboard)-.->id8[(bl:archivevault)];
    id1(offboard)-.->id9[(all:figures)];
    id1(offboard)--train_files.parquet --->id6[/re-train models/]
    id6[/re-train models/]-->id2(predict);
    id2(predict)--.update predicted labels--->id9[(all:figures)];
    id2(predict)-->id3(onboard);
```
