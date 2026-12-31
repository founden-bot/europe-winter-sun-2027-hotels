# Southern Europe Winter Sun Small Hotels (Q1 2027 Open Dataset)

Structured comparison of **17 Mediterranean and Atlantic European cities** for January to March 2027, compiled from direct hotel-website checks (indoor, heated, and year-round swimming pools; rooms with private balconies or terraces), 2027 municipal hotel tax schedules (checked `2026-12-26`), and dated Booking.com 8.0+ room counts at or under EUR 150/night (checked `2026-12-27`).

- Interactive map comparison (EN): https://boutiqo.co/winter-sun-2027?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027
- Deutsch: https://boutiqo.co/de/wintersonne-2027?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027
- Francais: https://boutiqo.co/fr/soleil-hiver-2027?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027
- Nederlands: https://boutiqo.co/nl/winterzon-2027?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027
- Espanol: https://boutiqo.co/es/sol-de-invierno-2027?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027
- Live JSON / CSV / Markdown API (no key required): `https://boutiqo.co/api/atlas/winter-sun-2027`
- Public read-only MCP server for ChatGPT & Claude: `https://boutiqo.co/api/mcp`

## 17 Southern Cities Compared (South to North)

| City | Quiet Quarter | Winter Pools | Private Balconies | Jan 22-24 <=EUR 150 | Feb 12-14 <=EUR 150 | 2-Night City Tax (2a) | City Map |
|---|---|---:|---:|---:|---:|---:|---|
| Marbella, Spain | The Golden Mile (Milla de Oro) | 1 of 4 | 3 | Not counted | Not counted | n/a | [Map](https://boutiqo.co/cities/marbella?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Malaga, Spain | Soho & Ensanche Centro | 0 of 2 | 9 | 61/113 (54%) | 43/112 (38%) | n/a | [Map](https://boutiqo.co/cities/malaga?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Granada, Spain | Albaicín | 0 of 0 | 4 | 87/117 (74%) | 46/112 (41%) | n/a | [Map](https://boutiqo.co/cities/granada?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Seville, Spain | Santa Cruz | 3 of 16 | 23 | 107/191 (56%) | 42/189 (22%) | n/a | [Map](https://boutiqo.co/cities/seville?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Athens, Greece | Kolonaki & Lycabettus | 2 of 7 | 28 | 428/570 (75%) | 413/579 (71%) | EUR 6.00 | [Map](https://boutiqo.co/cities/athens?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Palermo, Italy | Politeama & Libertà | 2 of 3 | 12 | Not counted | Not counted | n/a | [Map](https://boutiqo.co/cities/palermo?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Lisbon, Portugal | Avenida da Liberdade & Torel | 5 of 8 | 21 | 226/334 (68%) | 208/335 (62%) | EUR 16.00 | [Map](https://boutiqo.co/cities/lisbon?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Valencia, Spain | Eixample & Pla del Remei | 0 of 4 | 3 | 69/151 (46%) | 60/154 (39%) | n/a | [Map](https://boutiqo.co/cities/valencia?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Palma de Mallorca, Spain | Calatrava & Old Town | 5 of 18 | 19 | Not counted | Not counted | EUR 3.32 | [Map](https://boutiqo.co/cities/palma-de-mallorca?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Sorrento, Italy | Sant'Agnello | 2 of 22 | 28 | Not counted | Not counted | n/a | [Map](https://boutiqo.co/cities/sorrento?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Naples, Italy | Chiaia | 0 of 2 | 21 | Not counted | Not counted | EUR 20.00 | [Map](https://boutiqo.co/cities/naples?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Porto, Portugal | Cedofeita & Arts District | 3 of 6 | 12 | 169/195 (87%) | 161/192 (84%) | EUR 12.00 | [Map](https://boutiqo.co/cities/porto?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Barcelona, Spain | Vila de Gràcia | 3 of 20 | 26 | 138/432 (32%) | 23/419 (5%) | EUR 33.60 | [Map](https://boutiqo.co/cities/barcelona?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Rome, Italy | Campo Marzio & Popolo | 1 of 2 | 25 | 260/660 (39%) | 126/587 (21%) | EUR 30.00 | [Map](https://boutiqo.co/cities/rome?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Dubrovnik, Croatia | Ploče | 4 of 9 | 11 | Not counted | Not counted | n/a | [Map](https://boutiqo.co/cities/dubrovnik?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Marseille, France | Endoume & Corniche | 5 of 7 | 8 | Not counted | Not counted | n/a | [Map](https://boutiqo.co/cities/marseille?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |
| Nice, France | Cimiez | 2 of 4 | 16 | 112/129 (87%) | 67/127 (53%) | EUR 12.40 | [Map](https://boutiqo.co/cities/nice?utm_source=github&utm_medium=open_data&utm_campaign=winter_sun_2027) |

## Files in This Repository

- `winter_sun_cities_2027.csv`: Flat CSV table for spreadsheets, DuckDB, and pandas.
- `winter_sun_cities_2027.json`: Structured JSON with coordinates, pool/balcony counts, dated room checks, and Boutiqo map URLs.

## Methodology & Data Integrity

- **Zero invented nightly rates:** Booking.com room counts reflect hotels rated 8.0+ with a room for two at EUR 150/night or less on the check date. Cities outside that 30-city count remain `null` / `Not counted` rather than estimated.
- **Hotel-website traits:** Indoor/heated/year-round pools and private balconies (excluding French balconies) are read from each hotel's own website.
- **License:** CC BY 4.0 (attribution to [Boutiqo](https://boutiqo.co/methodology)).
