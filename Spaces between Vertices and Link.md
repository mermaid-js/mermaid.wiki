A single space is allowed between a vetices and the link. However there should not be any space between a vertex and its text and a link and its text. The old syntax of graph declaration will also work and hence this new feature is optional and is introduce to improve readablity. Below is the new declaration of the graph which is also valid along with the old declaration of the graph as described in the graph example on the home wiki page.

```
graph LR;
    A[Hard edge] -->|Link text| B(Round edge);
    B --> C{Decision};
    C -->|One| D[Result one];
    C -->|Two| E[Result two];
```