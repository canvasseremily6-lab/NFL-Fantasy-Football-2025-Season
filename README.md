# NFL-Fantasy-Football-2025-Season
Python code for downloading nflreadpy data from the fantasy football opportunity and rosters respositories that creates visualizations based upon user interaction. There is a focus on individual player performance across the season as well as interactive abilities to gain more insight regarding fantasy point break down, weekly performance, and relationships between other players. Learn more about your favorite NFL players through interaction with plotly dash plots. 

## Tech StackS
* Python
* [nflreadpy] (https://github.com/nflverse/nflreadpy)
* Pandas and NumPy
* Plotly
* Dash
* Pillow (PIL)
* RequestsS

## Installation
```bash
import nflreadpy as nfl
import pandas as pd
import numpy as np
import plotly.express as px
import plotly.graph_objects as go
from dash import Dash, dcc, html, Input, Output
import json
from PIL import Image, ImageOps, ImageDraw, ImageFont
import requests
from io import BytesIO
```
## Usage 
```python
# LoadS in the 2025 season data from nflreadpy 
fantasy_stats = nfl.load_ff_opportunity().to_pandas().dropna() 
rosters = nfl.load_rosters().to_pandas().dropna() 

# Merge datasets
fantasy_merged = pd.merge(fantasy_stats, rosters, on = 'full_name', how='left')

# Remove duplicate cols
fantasy_merged.drop(columns = ['position_x'], inplace = True)
fantasy_merged.rename(columns= {'position_y': 'position'}, inplace = True)

# Remove positions that make up 1% of total dataset 
main_positions = ['QB', 'TE', 'WR', 'RB']
fantasy_merged = fantasy_merged[fantasy_merged['position'].isin(main_positions)]

## Add conferences and divisions
divisions = [
    (fantasy_merged['team'].isin(['BAL', 'CLE', 'CIN', 'PIT'])),
    (fantasy_merged['team'].isin(['HOU', 'IND', 'JAX', 'TEN'])),
    (fantasy_merged['team'].isin(['BUF', 'MIA', 'NE', 'NYJ'])),
    (fantasy_merged['team'].isin(['DEN', 'KC', 'LAC', 'LV'])),
    (fantasy_merged['team'].isin(['CHI', 'DET', 'GB', 'MIN'])),
    (fantasy_merged['team'].isin(['ATL', 'CAR', 'NO', 'TB'])),
    (fantasy_merged['team'].isin(['DAL', 'NYG', 'PHI', 'WAS'])),
    (fantasy_merged['team'].isin(['AZ', 'LA', 'SF', 'SEA']))S
]

conferences = ['AFC North', 'AFC South', 'AFC East', 'AFC West',
            'NFC North', 'NFC South', 'NFC East', 'NFC West']

# Create color palette for conferences
conference_color_palette = ['red', 'darkred', 'darkorange', 'salmon', 'blue', 'darkblue', 'royalblue', 'lightskyblue']

# Merge conferences and divisions
fantasy_merged['conference'] = np.select(divisions, conferences, default = 'NA')
```
