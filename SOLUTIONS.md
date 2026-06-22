# Solutions Guide

The completed notebook for your actual assignment is [2_Vorlage.ipynb](2_Vorlage.ipynb). This file covers the other groups so the repository is useful as a broader cheat sheet.

## Common Notes

- `Seattle Weather` has daily rows from `2012-01-01` to `2015-12-31`.
- `airports.csv` has a column naming trap: the last header is `longitude ` with a trailing space.
- A safe first step for the airports data is:

```python
df_airports = pd.read_csv("data_group_work/airports.csv")
df_airports.columns = df_airports.columns.str.strip()
```

## Group 1: Scatterplot with Seattle Weather

Recommended idea:
- Plot `temp_max` against `temp_min`
- Use `weather` as color
- Optionally use `wind` as marker size

Why this works:
- Scatterplots are best for relationships between numeric variables.
- `temp_max` and `temp_min` are strongly related, so the shape is easy to interpret.
- Coloring by `weather` adds a useful categorical layer without making the chart unreadable.

Example direction:

```python
# Matplotlib
plt.figure(figsize=(10, 6))
for weather_type, color in {
    "sun": "#f4a261",
    "rain": "#457b9d",
    "fog": "#8d99ae",
    "drizzle": "#2a9d8f",
    "snow": "#6d597a",
}.items():
    subset = df_weather[df_weather["weather"] == weather_type]
    plt.scatter(
        subset["temp_min"],
        subset["temp_max"],
        alpha=0.6,
        s=25,
        label=weather_type,
        color=color,
    )

plt.title("Seattle weather: minimum vs maximum daily temperature")
plt.xlabel("Minimum temperature (deg C)")
plt.ylabel("Maximum temperature (deg C)")
plt.legend(title="Weather")
plt.tight_layout()
plt.show()
```

```python
# Seaborn
sns.scatterplot(
    data=df_weather,
    x="temp_min",
    y="temp_max",
    hue="weather",
    size="wind",
    alpha=0.7,
)
```

```python
# Plotly
px.scatter(
    df_weather,
    x="temp_min",
    y="temp_max",
    color="weather",
    size="wind",
    hover_data=["date", "precipitation"],
    title="Seattle weather: minimum vs maximum daily temperature",
    labels={
        "temp_min": "Minimum temperature (deg C)",
        "temp_max": "Maximum temperature (deg C)",
    },
)
```

```python
# Altair
alt.Chart(df_weather).mark_circle(size=60, opacity=0.6).encode(
    x=alt.X("temp_min:Q", title="Minimum temperature (deg C)"),
    y=alt.Y("temp_max:Q", title="Maximum temperature (deg C)"),
    color=alt.Color("weather:N", title="Weather"),
    tooltip=["date:T", "weather:N", "temp_min:Q", "temp_max:Q", "wind:Q"],
)
```

## Group 3: Bar Chart with Seattle Weather

Recommended idea:
- Count how many days of each weather type occur in each year

Why this works:
- Bar charts are strong for category comparisons.
- Weather categories are a clean categorical target.
- Grouping by year keeps the chart informative without being too dense.

Preparation:

```python
weather_counts = (
    df_weather.groupby(["year", "weather"], as_index=False)
    .size()
    .rename(columns={"size": "days"})
)
```

Example direction:

```python
# Matplotlib
pivot_counts = weather_counts.pivot(index="weather", columns="year", values="days")
pivot_counts.plot(kind="bar", figsize=(11, 6), color=["#457b9d", "#2a9d8f", "#e9c46a", "#e76f51"])
plt.title("Seattle weather: number of days per weather type and year")
plt.xlabel("Weather type")
plt.ylabel("Number of days")
plt.xticks(rotation=0)
plt.tight_layout()
plt.show()
```

```python
# Seaborn
sns.barplot(data=weather_counts, x="weather", y="days", hue="year")
```

```python
# Plotly
px.bar(
    weather_counts,
    x="weather",
    y="days",
    color="year",
    barmode="group",
    title="Seattle weather: number of days per weather type and year",
)
```

```python
# Altair
alt.Chart(weather_counts).mark_bar().encode(
    x=alt.X("weather:N", title="Weather type"),
    y=alt.Y("days:Q", title="Number of days"),
    color=alt.Color("year:N", title="Year"),
    xOffset="year:N",
)
```

## Group 4: Geographic Maps with Airports

Important repo-specific issue:
- Strip the airport column names before doing anything else.
- Group 4 is explicitly told in the task file to focus on `Plotly` and `Altair`.

Preparation:

```python
df_airports = pd.read_csv("data_group_work/airports.csv")
df_airports.columns = df_airports.columns.str.strip()

airport_counts_by_state = (
    df_airports.groupby("state", as_index=False)
    .size()
    .rename(columns={"size": "airport_count"})
)

df_airports = df_airports.merge(airport_counts_by_state, on="state", how="left")
```

Plotly solution:

```python
fig = px.scatter_geo(
    df_airports,
    lat="latitude",
    lon="longitude",
    color="airport_count",
    hover_name="name",
    hover_data=["city", "state", "iata"],
    scope="usa",
    title="US airports in the dataset",
    color_continuous_scale="Viridis",
)
fig.update_traces(marker=dict(size=5, opacity=0.65))
fig.show()
```

Altair solution:

```python
alt.Chart(df_airports).mark_circle(opacity=0.55).encode(
    longitude="longitude:Q",
    latitude="latitude:Q",
    size=alt.Size("airport_count:Q", title="Airports in state"),
    color=alt.Color("airport_count:Q", title="Airports in state", scale=alt.Scale(scheme="tealblues")),
    tooltip=["name:N", "city:N", "state:N", "iata:N", "airport_count:Q"],
).properties(
    width=700,
    height=450,
    title="US airports in the dataset"
).project(
    type="albersUsa"
)
```

If you want a cleaner map for class presentation, filter to the contiguous US or aggregate to state level before plotting. Alaska contributes many rows and can visually dominate the map.
