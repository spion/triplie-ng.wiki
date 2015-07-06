To strip mIRC color codes, you can use the following sed snippet

```bash
sed -r 's/[\x02\x1F\x0F\x16]|\x03(\d\d?(,\d\d?)?)?//'
```

i.e.

```bash
cat log.txt | 
sed -r 's/[\x02\x1F\x0F\x16]|\x03(\d\d?(,\d\d?)?)?//' |
triplie config.yaml --feed --regex '(?<year>\d+)-(?<month>\d+)-(?<day>)T(?<hour>\d+):(?<minute>\d+):(?<second>\d+)Z\s+(?<nick>.+):\s+(?<text>.+)'
```