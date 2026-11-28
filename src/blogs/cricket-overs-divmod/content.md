ಬೆಂಗಳೂರಿನಲ್ಲಿ ನಡೆಯುವ ಶಾಲಾ ಕ್ರಿಕೆಟ್ ಪಂದ್ಯದಲ್ಲಿ 17 ಮಾನ್ಯ ಎಸೆತಗಳಾಗಿವೆ. ಸ್ಕೋರ್‌ಬೋರ್ಡ್ 2.5 ಓವರ್ ಎಂದು ತೋರಿಸುತ್ತದೆ. ಮುಂದಿನ ಎಸೆತವೂ ಮಾನ್ಯವಾಗಿದ್ದರೆ ಸ್ಕೋರ್‌ಬೋರ್ಡ್ ಏನು ತೋರಿಸಬೇಕು?

ಒಂದು ಓವರ್‌ಗೆ ಆರು ಮಾನ್ಯ ಎಸೆತಗಳು ಬೇಕು. 17 ಅನ್ನು 6ರಿಂದ ಭಾಗಿಸಿದರೆ ಭಾಗಲಬ್ಧ 2 ಮತ್ತು ಶೇಷ 5. ಇನ್ನೊಂದು ಮಾನ್ಯ ಎಸೆತದ ನಂತರ ಒಟ್ಟು 18. ಈಗ ಮೂರು ಓವರ್‌ಗಳು ಪೂರ್ಣವಾಗಿವೆ. ಆದ್ದರಿಂದ ಉತ್ತರ **3.0**. ನಡುವೆ ಒಂದು ವೈಡ್ ಆದರೆ ಮಾನ್ಯ ಎಸೆತಗಳ ಸಂಖ್ಯೆ 17ರಲ್ಲೇ ಇರುತ್ತದೆ. ಆಗ ಓವರ್‌ಗಳ ಸೂಚನೆ **2.5** ಆಗಿಯೇ ಉಳಿಯುತ್ತದೆ.

### ಪೈಥಾನ್‌ನಲ್ಲಿ ಪರೀಕ್ಷಿಸಿ · Try it in Python

```python
def overs_label(valid_balls):
    full_overs, remaining_balls = divmod(valid_balls, 6)
    return f"{full_overs}.{remaining_balls}"

for balls in [0, 5, 6, 17, 18, 19]:
    print(balls, overs_label(balls))
```

Here the input is a non-negative integer. The dot separates two counts. Reading 2.5 as two and a half overs would give 15 valid balls, but the scoreboard means two completed overs and five more balls, or 17. Returning a string keeps the two counts visible.

### ನೀವೇ ಪ್ರಯತ್ನಿಸಿ · Work backwards

ಸ್ಕೋರ್‌ಬೋರ್ಡ್ 4.2 ಎಂದು ತೋರಿಸಿದರೆ ಎಷ್ಟು ಮಾನ್ಯ ಎಸೆತಗಳಾಗಿವೆ? ನಿಮ್ಮ ಉತ್ತರವನ್ನು ಮೇಲಿನ ಕೋಡ್‌ನಲ್ಲಿ ಪರೀಕ್ಷಿಸಿ.

**ಉತ್ತರ / Answer:** ನಾಲ್ಕು ಪೂರ್ಣ ಓವರ್‌ಗಳಲ್ಲಿ 24 ಮಾನ್ಯ ಎಸೆತಗಳು. ಇನ್ನೆರಡು ಸೇರಿಸಿದರೆ **26**. In code, `4 * 6 + 2` gives 26 and `overs_label(26)` gives `"4.2"`.

[ಕನ್ನಡ–English interactive scorecard](https://lmo0317.github.io/modumath-probability-lab/kn/scorecard.html)

ಈ ಅಭ್ಯಾಸವನ್ನು ದಕ್ಷಿಣ ಕೊರಿಯಾದ ModuMath ತಂಡ ಸಿದ್ಧಪಡಿಸಿದೆ.
