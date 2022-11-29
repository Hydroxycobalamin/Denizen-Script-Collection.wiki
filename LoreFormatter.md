Lore Formatter is a scripter utility, which formats your lore automatically.

```DenizenScript 
# Sample usage
sample_item:
    type: item
    debug: false
    data:
        lore:
        - [line]
        - <gold>This is my fancy lore. It's especially long but I'd like to split it into more lines, but I'm to lazy to do that manually.
        - [line]
        - <bold>This is just bold text.
        - [line]
    material: stick
    display name: Fancy Stick
    lore:
    - <script[sample_item].proc[format_lore]>
```

Output

![](https://image.icecapa.de/lore_formatter.png)