Welcome to the macro-syntax-extensions wiki!

# Usage

## Defining methods
```
functions

    func func1 as {
        params
            param par1
            param par2
        end_params
        
        // Code goes here...
        
    }

end_functions
```

## Calling methods
```
with(instance_or_object_id_here) {
    exec(func1,par1_value,par2_value);
}
```