Welcome to the rapidfire wiki!

Just sharing some cool plots for different datasets!

Pokemon type chart for pokemon dataset

```js
// --- 1. Define a "base" selection for each interaction (Unchanged) ---
const $brush_select = vg.Selection.intersect();
const $type1_select = vg.Selection.union();
const $type2_select = vg.Selection.union();

// --- 2. Define "derived" filters for each plot (Unchanged) ---
const $plot1_filter = vg.Selection.intersect({ 
  include: [$type1_select, $type2_select] 
});
const $plot2_filter = vg.Selection.intersect({ 
  include: [$brush_select, $type2_select] 
});
const $plot3_filter = vg.Selection.intersect({ 
  include: [$brush_select, $type1_select] 
});

// --- 3. Build the plots ---
vg.vconcat(

  // --- Plot 1: Attack vs. Defense Scatterplot (Unchanged) ---
  vg.plot(
    vg.grid(true),
    vg.dot(
      vg.from("pokemon_view", { filterBy: $plot1_filter }),
      {
        x: "Attack",
        y: "Defense",
        fill: "Type 1",
        shape: "Legendary",
        stroke: "black",
        strokeWidth: 0.5,
        title: vg.sql`CONCAT(Name, ' (', "Type 1", COALESCE(CONCAT('/', "Type 2"), ''), ')')`,
        tip: true
      }
    ),
    vg.intervalXY({ as: $brush_select }),
    vg.colorScheme("observable10"),
    vg.colorDomain(vg.Fixed),
    vg.xLabel("Attack →"),
    vg.yDomain(vg.Fixed),
    vg.xDomain(vg.Fixed),
    vg.yLabel("↑ Defense"),
    vg.width(width),
    vg.height(400)
  ),
  
  // --- Container for the two bar charts ---
  vg.hconcat(
    
    // --- Plot 2: Pokémon Count by Type 1 (Highlight removed) ---
    vg.plot(
      vg.barX(
        vg.from("pokemon_view"), 
        {
          x: vg.count(),
          y: "Type 1",
          fill: "#ccc",
          fillOpacity: 0.3,
          sort: {y: "-x"}
        }
      ),
      vg.barX(
        vg.from("pokemon_view", { filterBy: $plot2_filter }), 
        {
          x: vg.count(),
          y: "Type 1",
          fill: "Type 1",
          sort: {y: "-x"}
        }
      ),
      vg.toggleY({ as: $type1_select }),
      // vg.highlight({ by: $type1_select }), <-- REMOVED THIS LINE
      vg.colorScheme("observable10"),
      vg.colorDomain(vg.Fixed),
      vg.xLabel("Count (Type 1) →"),
      vg.yLabel(null),
      vg.width(width / 2),
      vg.height(300),
      vg.marginLeft(100)
    ),

    // --- Plot 3: Pokémon Count by Type 2 (Highlight removed) ---
    vg.plot(
      vg.barX(
        vg.from("pokemon_view"), 
        {
          x: vg.count(),
          y: vg.sql`COALESCE("Type 2", 'None')`,
          fill: "#ccc",
          fillOpacity: 0.3,
          sort: {y: "-x"}
        }
      ),
      vg.barX(
        vg.from("pokemon_view", { filterBy: $plot3_filter }), 
        {
          x: vg.count(),
          y: vg.sql`COALESCE("Type 2", 'None')`,
          fill: vg.sql`COALESCE("Type 2", 'None')`,
          sort: {y: "-x"}
        }
      ),
      vg.toggleY({ as: $type2_select }),
      // vg.highlight({ by: $type2_select }), <-- REMOVED THIS LINE
      vg.colorScheme("observable10"),
      vg.colorDomain(vg.Fixed),
      vg.xLabel("Count (Type 2) →"),
      vg.yLabel(null),
      vg.width(width / 2),
      vg.height(300),
      vg.marginLeft(100)
    )
  )
);
```