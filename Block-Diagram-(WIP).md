## Syntax suggestion for layout (paperware)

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

## Edges

The edges works as they do in flowcharts. From one node to the other based on the id. There will be no auto-layout but a a line from one node to the other.

```
block
  A --> B
```
Would render like this:

<img width="398" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/705b11d0-3395-4955-aa92-8628a4258278">

If nodes do not have overlapping the arrow would be between their centers.

If nodes overlap then arrows must connect middles of overlapping parts

<img src="https://github.com/mermaid-js/mermaid/assets/2842432/88e3af8d-c1d8-4f4b-bc82-54aa8b763a83" height=250 alt="arrow between centers"/>
<img src="https://github.com/mermaid-js/mermaid/assets/2842432/d0f1ab26-c5ff-4efc-8c73-d949f06cc8c3" height=250 alt="arrow between overlapping parts">

## Combined edges / Block arrows

In some cases an edge can take size of the whole block

<img src="https://github.com/mermaid-js/mermaid/assets/2842432/bf051251-f56a-487b-865b-cf91c75e05d8" height=250 />

<img src="https://github.com/mermaid-js/mermaid/assets/2842432/6551c7e2-50e7-4a0f-adbc-a6672a96e0d2" height=250 />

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

## Width

A block with a width attached will use multiple blocks. For instance:

```
block
   A:2 B
```

<img width="452" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/86475ee9-7511-4205-9791-71c8d7023250">

If you have discrepancies the missing blocks are empty. For instance in the following block diagram you have full width block followed with another row with one block, B, using 2/3 of the width:
```
block
   direction TB
   A
   block
     columns 3
     B:2
   end
```
Here you can se this rendered:

<img width="295" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/f5ee7304-238c-48c5-9bc0-b477d7b3dbbe">

**The default width for a block is 1**. In the example below A will use half of the space.
```
block
   columns 2
   A
```

## Space

Sometimes you might want to insert an empty block that still use space. This can be facilitated using a space block. as per the following example:

```
block
   block
     space:2 id1["X"]
   end
   block
     space id2["X"]
   end
   block
     id3["X"]
   end
```

In the rendered image you can see the nameless blocks with a dashed border, in a real diagram they would be invisisble. 

<img width="363" alt="image" src="https://github.com/mermaid-js/mermaid/assets/5837277/94253e49-3c7e-4282-8118-54170cd0d0e8">

## Padding and border

We need an intuitive way to specify if a block should have padding or not and it should have a border...

## classDef

These statements should work in the same way as in flowcharts