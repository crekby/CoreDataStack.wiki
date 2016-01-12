## This chapter shows code examples for using CoreDataStack framework.

### Initialisation

In this method to you given more control, you can initialise your own contexts and configure them as you like.
In this case you should know one simple rule: **Both context must be linked with the same persistence store coordinator**

`- (instancetype)initWithModel:(NSManagedObjectModel*)model managedObjectContext:(NSManagedObjectContext*)context readOnlyManagedObjectContext:(NSManagedObjectContext*)readOnlyContext`

Use this method to simple initialisation, pass your model, store name and type, and the rest will be done for you. Method creates and initialise contexts by default.

`- (instancetype)initWithModel:(NSManagedObjectModel *)model storeName:(NSString *)storeName storeType:(NSString *)storeType`

***

### Operation executions

You have several chooses for executing operations, you can execute blocks separately in main thread context or background thread context, as a block parameter you get respective context:

`- (void)executeOperation:(void (^)(NSManagedObjectContext *context))backgroundOperation`

`- (void)executeMainThreadOperation:(void (^)(NSManagedObjectContext *context))mainThreadOperation`

Or you can execute first operation in a background thread context and pass results to main context with next method, as background block parameter you get background context, and you should return NSArray of result or nil, for main thread block as parameters you get error, if something happened during saving background operation and array of results from background operation but in main thread context:

`- (void)executeOperation:(BackroundOperationWithResultBlock)backgroundOperation mainThreadOperation:(MainThreadOperationWithResultBlock)mainThreadOperation`

For example:
        
        [manager executeOperation:^id(NSManagedObjectContext *context) {
           NSPredicate *predicate = [NSPredicate predicateWithFormat:@"%K == %@", @"property", @"1"];
           NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Test"];
           request.predicate = predicate;
           return [context executeFetchRequest:request error:nil];
        } mainThreadOperation:^void(NSError *error, id result) {
           //use result for UI elements
        }];