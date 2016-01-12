# Google with Search-Completion (Ruby)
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
# Immediate numeric calculation (Using bc)
```
[[completion]]
type="numeric_expression"
trigger="([0-9]+.*)"
command="echo 'scale=6;{}' | bc"
```
