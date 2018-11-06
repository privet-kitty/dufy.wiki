You can deal with the Munsell color system in the same way as other color spaces:

```lisp
(dufy:munsell-to-xyz "3.2R 4.5/6.1")
;; => 0.19362651748394688d0
;;    0.15142718526032797d0
;;    0.12281280741243561d0
   
(dufy:munsell-to-xyz "3.2R 4.5/86.1")
;; => 1.7829826744317545d0
;;    0.13203741531162577d0
;;    -0.02903836122088697d0
```

The converters are based on [Munsell renotation data](https://www.rit.edu/cos/colorscience/rc_munsell_renotation.php). In the second example `munsell-to-xyz` extrapolate the colors far out of the data (and the MacAdam limits, of course), which is meaningless in many cases but will be necessary to process the boundary colors. Both inter- and extrapolation are done via LCh<sub>ab</sub> color space.

```lisp
(dufy:munsell-to-mhvc "3.2R 4.5/6.1")
;; => 1.28d0
;;    4.5d0
;;    6.1d0
   
(dufy:mhvc-to-xyz 1.28 4.5 6.1)
;; => 0.19362651748394688d0
;;    0.15142718526032797d0
;;    0.12281280741243561d0
```

`munsell` is the standard string notation of Munsell color. `mhvc` is its three-number expression, which will be easier to deal with in some cases. A hue number of `mhvc` corresponds to a hue string of `munsell` as follows:

| Hue in `mhvc` | Hue in `munsell` |
| -------------------- | --------------------- | 
| 0 to 4 | 10RP (=0R) to 10R (=0YR) |
| 4 to 8 | 10R (=0YR) to 10YR (=0Y) |
| ... | ... |
| 36 to 40 | 10P (=0RP) to 10RP (=0R) |

The hue of of `mhvc` is a circle group: i.e. hues outside the interval [0, 40] are acceptable:

```lisp
(dufy:mhvc-to-munsell 400.0 4.5 6.1) ; the same as (0.0 4.5 6.1)
;; => "0.00R 4.50/6.10"
```

There are some more points to remember: First, since the [Munsell renotation data](https://www.rit.edu/cos/colorscience/rc_munsell_renotation.php) is measured not with illuminant D65, but with C, the converters like `mhvc-to-xyz` do the (Bradford) transformation from C to D65. If you want to use a direct converter with illuminant C, for e.g. accuracy or efficiency, the converters with suffix `-illum-c` are available under illuminant C: `munsell-to-lchab-illum-c`, `lchab-to-munsell-illum-c`, `mhvc-to-lchab-illum-c`, `lchab-to-mhvc-illum-c`, `munsell-to-xyz-illum-c`, `mhvc-to-xyz-illum-c`, `xyz-to-mhvc-illum-c`, `xyz-to-munsell-illum-c`. 

Second, if you want to know the gamut of the Munsell renotation data, you can find the maximum chroma for a given hue and value by `max-chroma-in-mrd`:

```lisp
(dufy:max-chroma-in-mrd 1.28 4.5) ; V = 1.28, C = 4.5
;; => 24
(dufy:mhvc-to-xyz 1.28 4.5 6.1)
;; => 0.19362651667300654d0
;;    0.1514271852669221d0
;;    0.12281280847832986d0  ; interpolated, since 6.1 < 24
(dufy:mhvc-to-xyz 1.28 4.5 24.1)
;; => 0.378725146277375d0
;;    0.14933867420177885d0
;;    0.05430213863814263d0  ; extrapolated, since 24.1 > 24
```

## Example of Munsell-to-RGB conversion
Currently there's no single function to convert a color between the Munsell Color space and an arbitrary RGB space. Below is an example to convert a Munsell color to sRGB hex code (and invert it).
```lisp
;;;
;;; Munsell -> sRGB (hex color)
;;;

;; Defines a function for Bradford transformation from C to D65.
(dufy:define-cat-function c-to-d65 dufy:+illum-c+ dufy:+illum-d65+)
;; The following is equivalent:
(dufy:define-cat-function c-to-d65 dufy:+illum-c+ (dufy:rgbspace-illuminant dufy:+srgb+))

(defun munsell-to-srgb (munsell-string)
  (format nil "#~6,'0X"
	  (multiple-value-call #'dufy:xyz-to-rgbpack
	    (multiple-value-call #'c-to-d65
	      (dufy:munsell-to-xyz munsell-string))
	    :rgbspace dufy:+srgb+)))

(munsell-to-srgb "4.2R 5/8")
;; => "#B5615C"
(munsell-to-srgb "N 0.1")
;; => "#040404"


;;;
;;; sRGB (hex color) -> Munsell
;;;


(dufy:define-cat-function d65-to-c dufy:+illum-d65+ dufy:+illum-c+)

(defun srgb-to-munsell (hex-string)
  (multiple-value-call #'dufy:xyz-to-munsell
    (multiple-value-call #'d65-to-c
      (dufy:rgbpack-to-xyz
       (parse-integer hex-string :radix 16 :start 1)
       :rgbspace dufy:+srgb+))))

(srgb-to-munsell "#B5615C")
;; => "4.18R 5.00/8.03"
(srgb-to-munsell "#040404")
;; => "4.08P 0.10/0.03"
;; (These are different from the initial Munsell Colors, which is,
;; however, not due to dufy but to the quantization to 24-bit RGB.)

```