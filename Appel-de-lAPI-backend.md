```vuejs 
methods: {
    async fetchData() {
      this.message = await (await fetch(API_URL)).json();
    }
  }
```