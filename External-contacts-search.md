When in a recipient field, the `tab` key will autocomplete the current input with relevant email or names. This data can come from emails that are already stored and parsed in sup, but it can also come from outside programs through the `extra-contact-addresses` [[hook|Hooks]]. This hook takes nothing in input and gives back all known addresses for further completion by sup.

### goobook
Here's an example hook with [goobook](https://pypi.python.org/pypi/goobook/1.9), a tool to access your google account contacts:

```ruby
`goobook query ''`.split("\n").map do |line|
  matches = line.match(/^(?<email>[^\s]+)\t(?<name>[^\t]+)\t.*$/)
  "#{matches[:name]} <#{matches[:email]}>" if matches
end.compact
```

### abook
```ruby
  out = []
`abook --mutt-query ''`.each_line do |l| 
  line = ''
  l.chomp.split.each do |w|
    line << w.chomp
    line << ' '
  end
  out << line.strip unless line.strip.empty?
end
out
```