**Syntax suggestion for layout (paperware)**

### Simple block
<img width="280" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/81217345-3e54-496e-a4d3-bf795e1d32f2">

```
block
  columns 1
  block1[Block 1]
```

### Blocks next to each other

<img width="414" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/e3ab871b-e569-4af3-b615-c0c31861374e">

```
block
  columns 2
  block1[Block 1]
  block2[Block 2]
```

### Blocks in a column

<img width="217" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/2fb0f10b-6670-4296-9842-89207545131d">

```
block
  columns 1
  block1[Block 1]
  block2[Block 2]
```
### Different widths

<img width="427" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/b189c00b-e5c0-4d79-a5c1-8af426fd2e0f">

```
block
  columns 1
  block1[Block 1]
  
  block
     columns 2
     block2[Block 2]
     block3[Block 3]
  end %% End the compound block
```

### Arrows

<img width="455" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/1351fec0-71bf-43d8-bae2-4a8b444b1a12">

```
block
  columns 3
  block1[Block 1]
  <==>
  block2[Block 2]
```
or (equivalent)
```
block
  columns 3
  block1[Block 1] <==>  block2[Block 2]
```
### Vertical arrow

<img width="245" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/dcaca239-70e9-4f1b-8d22-057df56a516c">

```
block
  columns 1
  block1[Block 1]
  ^==v
  block2[Block 2]
```

## Auto columns

Amount of columns are automatically calculated. So specifying it is redundant.

The only scenario where we would need to specify this `columns 'H'` is where we have some other default for the whole graph, e.g.
```js
mermaid.initialize({
  theme: 'default',
  block: {
    columns: 3,
  },
});
```
and only then we would redefine this behavior for specific bock
```
block-beta

block
  block app
    columns auto %% or
    columns H %% or
    columns 5 
  end
end
```
**I found `auto` keyword to be more descriptive than `H` letter.** May be `columns 0` is ok as a default value too
