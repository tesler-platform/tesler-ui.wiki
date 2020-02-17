# postInvoke actions
When Tesler API responds to some user-initiated action with `rowMeta` containing `data.postActions` array, first element of that array is interpreted as some operation, that should be invoked after all appropriate resolvers for original action.

## postInvoke format

The only mandatory field for postInvokes is `type`, which should be one of [Core postInvokes types](#core-postinvokes) or custom string that [can be handled by client application](#custom-postinvokes).  
Other fields are different for each postInvoke type (see [interfaces/operation.ts](https://github.com/tesler-platform/tesler-ui/blob/master/src/interfaces/operation.ts) for details) and  

## Core postInvokes

Following postInvoke types are supported by Tesler UI Core:

### refreshBC

// TODO

### downloadFile

// TODO

### downloadFileByUrl

// TODO

### drillDown

// TODO

### openPickList

// TODO

### showMessage

// TODO

### postDelete

// TODO


## Customization

See [Custom postInvokes wiki page](https://github.com/tesler-platform/tesler-ui/wiki/Custom-postInvokes)