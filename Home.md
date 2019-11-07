Welcome to the macro-syntax-extensions wiki!

# Usage

## Instance methods

### Defining methods
```
functions

    // Member function using named parameters
    func func1 as {
        params
            param par1
            param par2
        end_params
        
        // Code goes here...
        var result = par1 + par2;
        
        // Return using ret macro 'keyword'
        ret result;
    }
    
    // Member function using 'built-in' args array
    func func2 as {
        ret args;
    }

end_functions
```

### Calling methods
```
var return_val;
with(instance_or_object_id_here) {
    return_val = exec(func1,par1_value,par2_value);
}
```

## Data structure foreach loop

### Syntax
```
// ds_list
foreach lst_values as_list res loop {
    
}

// ds_map
foreach map_values as_map res loop {

}

// ds_grid
foreach grd_data as_grid res loop {
    
}
```

## l-value macros
### Syntax
```
object.some_variable = "value";
```
The ```object``` macro assigns a variable to all instances of the current object index.

It does not work in with statements. There, you should still use ```object_index```.

## Shortened function arguments
### Syntax
```
ins = instance_create_depth(pos, 0, obj_object);   // pos macro
ins = point_distance(pos, x2, y2);    // pos macro
pos_array = [pos];    // Convert to array by adding square brackets

my_location = [phy_position];    // Easy array assignment
```