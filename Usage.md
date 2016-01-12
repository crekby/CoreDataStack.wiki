## This chapter shows code examples for using CoreDataStack framework.

### Initialisation

In this method to you given more control, you can initialise your own contexts and configure them as you like.
In this case you should know one simple rule: **Both context must be linked with the same persistence store coordinator**

`- (instancetype)initWithModel:(NSManagedObjectModel*)model managedObjectContext:(NSManagedObjectContext*)context readOnlyManagedObjectContext:(NSManagedObjectContext*)readOnlyContext`

Use this method to simple initialisation, pass your model, store name and type, and the rest will be done for you. Method creates and initialise contexts by default.

`- (instancetype)initWithModel:(NSManagedObjectModel *)model storeName:(NSString *)storeName storeType:(NSString *)storeType`