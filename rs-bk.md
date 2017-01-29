# cfg
```rust
let mut cfg = Cfg::new()
```
open or create config on `~/vk.conf`

```rust
cfg.save(); // save current config
cfg.set("key", "value"); // value can be a number, &str, bool, json object!{}, etc..
let v = cfg.get("key").as_str(); // returns Option<value>. as_i32(), as_bool() can be used as well
//how to deal with options
match v {
  Some(x) => ...,
  None => ...
};
v.unwrap_or("default value");
```