
ds_ds_Saiteja — Submission structure

Files:
- notebook_1.ipynb            # This Colab notebook (run in order)
- csv_files/
    - daily_aggregated_trader_metrics.csv
    - merged_trader_sentiment.csv
    - summary_by_sentiment.csv
- outputs/
    - timeseries_total_pnl_sentiment.png
    - boxplot_pnl_by_sentiment.png
    - avg_leverage_by_sentiment.png (if produced)
    - winrate_by_sentiment.png
    - correlation_matrix.png
- ds_report.pdf (create a 1-2 page PDF summarizing methods & insights — see template below)

Notes:
- Data preprocessing decisions are in notebook_1.ipynb.
- Ensure the two datasets are loaded correctly; file paths may need adjustment.

Suggested quick insights to include in ds_report.pdf:
- Whether traders on average made more/less on Greed vs Fear days (use summary_by_sentiment.csv).
- Whether leverage usage changes with sentiment.
- Trade volume and win-rate observations.
