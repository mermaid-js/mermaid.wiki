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

## Layout direction

```
block-beta

block app["Application"]
direction LR
app --> client
app --> admin
client <--> admin
client["Client Application"]
admin["Admin Application"]
end
```
alt
```
block-beta

block app["Application"]
app 
<=0,2=>
block
  client <= 1,1 => admin
end
```


`direction=TB`
<img src="https://github.com/mermaid-js/mermaid/assets/2842432/5f939a8a-6220-4da8-91c5-4695689aef94" width=400/>
`direction=LR`
<img src="https://github.com/mermaid-js/mermaid/assets/2842432/ae3018b0-fe78-4b5e-b79b-383be80e4f71" width=400/>

Direction is inspired by `dot` language as well as `flex-direction` attribute.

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


## Referencing items

Since this very graph is a tree sometimes it could be more convenient to reference specific items of that tree. So we could avoid conflicts if a block is having the descendants with the same components as another block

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
  col1 --> row1:col2
  col2 --> row1:col3
end
block row3
  col1
  col2
  col3
  col1 --> row2:col2
  col2 --> row2:col3
end
```

<img src="https://github.com/mermaid-js/mermaid/assets/2842432/baae4b7e-6f79-47e8-82b4-fe86cec08c28" width=400/>

## Width

Not sure about width property. Perhaps this digit `3` shows that the width of that block equals to 3 columns:
```
UserInterface("User Interface (WPF, HTML5/CSS3, Swing)"):3
```
But in that very example it must be omitted, I think the default behavior should be 'max' (or may be 'min'), depending on graph properties. And that is not obvious what to do in case if one line contains 2 elements and the other contains 3. Perhaps we need a percentage. If a child block is only one, that its width is 100%. If there are 2 blocks, and they have like width modifiers set to 1 and 3 respectively, than their width is 25% and 75%. By default that modifier should be equal to 1. Or may be we need to support any other css / svg attributes