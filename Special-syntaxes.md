Although Rooby is trying to be as similar to Ruby as possible, there still are some syntaxes different from Ruby (most of them is caused by the immature hand-crafted parser's limitation) and should be aware of.

(We will be happy if you can help us solve these cases 😁.)

### Method calls in `while` statement's condition

In Ruby you can right `while statement` like this:

```ruby
i = 10
a = [1, 2, 3]

while i > a.length do
  i--
end
```

But in Rooby, you need to add a semicolon at the end of condition if you calls a method in it.

```ruby
i = 10
a = [1, 2, 3]

while i > a.length; do
  i--
end
```

This is because Rooby's parser will get confused when parsing the block, it will assume the block is for the `length` method instead of the `while statement`.