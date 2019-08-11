```
Ingredient
- id: int
- name: string
- description: string
```

```
Measurement
- ingredient: int # points to an Ingredient ID
- measurement: string
```

```
Cocktail
- id: int
- name: string
- instructions: string[]
- measurements: Measurement[]
- image: string
```
