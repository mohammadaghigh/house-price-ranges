# House prices as a range

A model that says "this flat is worth €67,500" sounds more certain than it is. This one gives a low, a middle and a high price, and I checked how often real asking prices fall inside.

![Expected range and asking price for 45 listings](images/ranges.png)

## Try it with your own flat

At the end of the notebook you enter the details of a flat that is not in the data:

```python
estimate(district="Riverside", area_m2=95, rooms=3, building_year=2012, floor=4,
         lift=1, condition="good", sea_distance_m=1200)
```

```
low       53500
middle    67500
high      99600
```

It also shows what changes when the same flat is renovated, older, without a lift or closer to the sea, and it warns you when a flat is outside what the model has seen.

## What came out

- Half of the middle estimates are within 7.3% of the asking price.
- The first version of the range was supposed to hold 90% of the listings and held 83%. After calibrating it on separate data it holds 92%.
- 64% of the listings outside the range really were over- or underpriced. If I only count those at least 10% outside, it is 85%, but then two thirds of the odd listings are missed.

## Files

- [analysis.ipynb](analysis.ipynb): the model, the checks and the estimate for a new flat
- `make_data.py`: creates the 6,000 listings
- `data/truth.csv`: the fair value behind each listing, used only to check the model at the end

```
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## Limits

The city and the listings are synthetic, so please do not price a real flat with it. Real listings have missing values, duplicates and details nobody writes down, and the errors would be larger.
