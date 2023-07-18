**Syntax suggestion for layout (paperware)**

### Simple block
<img width="280" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/81217345-3e54-496e-a4d3-bf795e1d32f2">

```
block
  block1["Block 1"]
```

### Blocks next to each other

<img width="414" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/e3ab871b-e569-4af3-b615-c0c31861374e">

```
block
  block1["Block 1"]
  block2["Block 2"]
```

### Blocks in a column

<img width="217" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/2fb0f10b-6670-4296-9842-89207545131d">

```
block
  columns 1
  block1["Block 1"]
  block2["Block 2"]
```
or
```
block
  direction TB
  block1["Block 1"]
  block2["Block 2"]
```


### Different widths

<img width="427" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/b189c00b-e5c0-4d79-a5c1-8af426fd2e0f">

```
block
  direction TB
  block1["Block 1"]
  
  block
     block2["Block 2"]
     block3["Block 3"]
  end %% End the compound block
```

### Block Arrows

This differs from regular edges as the arrow is really a block.

<img width="455" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/1351fec0-71bf-43d8-bae2-4a8b444b1a12">

```
block
  direction LR
  block1["Block 1"]
  <=1,1=>
  block2["Block 2"]
```
or (equivalent)
```
block
  direction LR
  block1["Block 1"] <=1,1=>  block2["Block 2"]
```
### Vertical arrow

<img width="245" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/dcaca239-70e9-4f1b-8d22-057df56a516c">

```
block
  direction TB
  block1["Block 1"]
  <=1,1=>
  block2["Block 2"]
```

## Auto columns

Amount of columns are automatically calculated. So specifying it is redundant unless you specifically want to set to a value. This could for instance be the case where you want a block to take half of the space. The default state is `columns auto`.

```
block-beta

block
  block app
    columns auto %% or
    columns 5 
  end
end
```

## Layout direction auto-change

Layout direction for nested blocks must be switched automatically

```
block-beta
direction TB

block row1
  col1
  col2
  col3
end
block row2
  col1
  col2
  col3
end
block row3
  col1
  col2
  col3
end
```

<img src="https://github.com/mermaid-js/mermaid/assets/2842432/bf6f5c8a-d859-45d6-b947-e150d3d8bf33" width=400/>

The same graph with `direction LR`

<img src="https://github.com/mermaid-js/mermaid/assets/2842432/cfc117d8-6c53-4ccc-a05f-ce00434a32f5" width=400/>
