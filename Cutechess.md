## SPRT

```bash
cutechess-cli \
  -engine cmd=littlewing-v0.2.0-35-g5794b90 \
  -engine cmd=littlewing-v0.2.0-34-gd296d22 \
  -each proto=xboard tc=40/10+0.1 \
  -openings file=2moves.pgn -repeat -rounds 10000 \
  -sprt elo0=0 elo1=5 alpha=0.05 beta=0.05 \
  -concurrency $(nproc) -pgnout games.pgn 
```

## Tournament

```bash
cutechess-cli \
  -engine cmd=/usr/local/bin/littlewing proto=xboard \
  -engine cmd=/usr/local/bin/sjaak proto=xboard \
  -engine cmd=/usr/local/bin/sayuri proto=uci \
  -engine cmd=/usr/local/bin/pigeon proto=uci \
  -each tc=40/10+0.1 \
  -openings file=2moves.pgn -repeat -rounds 10000 -recover -wait 10 \
  -concurrency $(nproc) -pgnout games.pgn -ratinginterval 10
```