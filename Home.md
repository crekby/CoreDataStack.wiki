# Welcome to the CoreDataStack wiki!

### General Description

CoreDataStack framework uses next Core Data Model:

![Scheme](http://s13.postimg.org/trn1kab7r/Untitled.png)

It contains next elements:

1. read only context (usually Main Thread).

2. context for changes (usually Background Thread).

3. Persistence store coordinator, it should be same for this contexts.

### Logic Description

Both context should be watching on the same persistence store coordinator. Background context should be used only for making changes to your data, for using your data in UI elements you should use Main Thread context. This practice is mandatory to avoid merge conflicts.

After executing operation in background context, it's saves changes and then merge this changes into main thread context. If some changes ware made in main thread context they will be reverted. Saving main thread context explicitly will crash application.

You can see usage examples on this [[page|Usage]].