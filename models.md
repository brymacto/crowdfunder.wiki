```
+-------------------------------------+  has_many backers (through pledges)---------------------------+
|PROJECT                              |  belongs to: owner (user) |USER                               |
|                                     +--------------------------->                                   |
| * name                              |                           | * email                           |
| * description                       |  has_many owned_projects  | * password                        |
| * funding_goal                      <---------------------------+ * first_namee                     |
| * start_date                        |  has_many backed_projects | * last_name                       |
| * end_date                          <-----------+  (through pledges)                                |
| * photos                            |           |               |                                   |
|                                     |           |               |                                   |
|                                     |           |               |                                   |
|                                     |           |              ++                                   |
|                                     |           |              ||                                   |
|                                     |           |              ||                                   |
++------------------------------------+           |              +------------------------------------+
 |                                                |              |                                     
 |                                            +------------------+                                     
 |has_many pledges                            |   | has_many pledges                                   
 |                                            |   |                                                    
 |                                            |   |                                                    
+v------------------------------------+       |   |               +-----------------------------------+
|PLEDGE                               |       |   |               |REWARD                             |
|                                     |       |   |               |                                   |
| *amount                             |       |   +---------------+ * name                            |
|                                     <-------+     belongs_to    | * description                     |
|                                     |             project       | * amount                          |
|                                     |                           | * backer_limit                    |
|                                     |                           |                                   |
|                                     |                           |                                   |
+-------------------------------------+                           +-----------------------------------+
```