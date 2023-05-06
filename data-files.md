# Read from data file
```lua
local file = {} -- Create a variable in which it will be stored
-- Here we are loading the file with the path, the mode "t" (Only text chunks.) and out variable in which we will load the config
local f,err = loadfile("path/to/file", "t", file) -- load the file
if f then
   f() -- run the chunk
   -- now file should now contain our data
   print(file.variable) -- table
else
   print(err)
end
```


# Write to data file