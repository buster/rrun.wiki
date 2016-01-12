# Completions
## Google with Search-Completion (Ruby)
```
[[completion]]
type="url"
trigger="g (.*)"
command="""
ruby -r uri -r net/http -r json -e '
q = \"{}\"
q_quoted = URI.escape(q)
suggestions = [q] + JSON.parse(Net::HTTP.get(URI.parse(\"http://suggestqueries.google.com/complete/search?client=firefox&q=#{q_quoted}\"))).last
puts suggestions.map {|s| s_quoted = URI.escape(s); \"Google for #{s}\thttps://www.google.com/search?q=#{s_quoted}\"}.join(\"\\n\")'
"""
```
## Chrome Bookmark completion (Ruby)
Requires the [jsonpath](https://rubygems.org/gems/jsonpath/) gem to be available in your ruby installation (`gem install jsonpath`).
```
[[completion]]
type="url"
trigger="url (.*)"
command="""
ruby -r json -r jsonpath -e'
bookmarks_hash = JSON.parse(File.read(File.expand_path(\"~/.config/google-chrome/Default/Bookmarks\", Dir.home)))
children = JsonPath.new(\"$..children\").on(bookmarks_hash).flatten
selector = \"{}\"
urls = children.select {|c| c.include?(\"name\") && c.include?(\"url\")}.map {|c| [c[\"name\"], c[\"url\"]]}
puts urls.map {|c| c.join(\"\\t\")}.grep(/#{selector}/i).join(\"\\n\")'
"""
```
## Immediate numeric calculation (Using bc)
```
[[completion]]
type="numeric_expression"
trigger="([0-9]+.*)"
command="echo 'scale=6;{}' | bc"
```
# Commands
## Copy to clipboard (Linux)
Install `xsel` first.
```
[[runner]]
type="numeric_expression"
command="printf '{}' | xsel --clipboard --input"
```