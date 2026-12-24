# .github-workflows-eitan_daily.yml
name: Eitan Daily Signal

on:
  schedule:
    # שלישי-שבת ב-06:00 UTC = 08:00 שעון חורף בישראל (אחרי ימי המסחר שני-שישי בארה"ב)
    - cron: "0 6 * * 2-6"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  run-signal:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install yfinance pandas numpy

      - name: Run Eitan daily signal
        env:
          EMAIL_USER: ${{ secrets.EMAIL_USER }}
          EMAIL_APP_PASSWORD: ${{ secrets.EMAIL_APP_PASSWORD }}
          EMAIL_TO: ${{ secrets.EMAIL_TO }}
        run: python eitan_daily.py

      - name: Save daily log to repository
        run: |
          git config user.name "Eitan Bot"
          git config user.email "eitan-bot@users.noreply.github.com"
          git add eitan_daily_log.txt
          git diff --staged --quiet || (git commit -m "Daily Eitan log update" && git push)
