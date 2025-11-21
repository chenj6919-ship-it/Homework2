import pandas as pd

url = "https://raw.githubusercontent.com/yibesh/-2025_Artifical-Intelligence-/main/time_series_data_human_activities.csv"

df = pd.read_csv(url)
print(df.head())
print(df.shape)
