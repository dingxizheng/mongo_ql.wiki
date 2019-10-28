
### `$add`
```ruby
sub_total + tax #=> { "$add": ["$sub_total", "$tax"] }
```

### `$multiply`
```ruby
sub_total * tax_rate #=> { "$multiply": ["$sub_total", "$tax_rate"] }
```
