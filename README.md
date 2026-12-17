# VELTRIX volume

Each completed day's Bybit volume at price tick (BTCUSD, ETHUSD), summed from Bybit's public daily trade files (https://public.bybit.com/trading/) for the VELTRIX charts. One file a day, gzipped: a version byte (1), then LEB128 varints in columns: the count, the tick steps (zigzag), all sell volumes, all buy volumes.
