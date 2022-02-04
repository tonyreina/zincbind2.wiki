Link to the GraphiQL end point: https://api.zincbind.net/

Sample query:
```
query familySites {
  zincsites(family: "C4") {
    edges {
      node {
        metals {
          edges {
            node {
              id
            }
          }
        }
        id
        chainInteractions {
          edges {
            node {
              site {
                id
              }
              sequence
            }
          }
        }
      }
    }
  }
}
```
