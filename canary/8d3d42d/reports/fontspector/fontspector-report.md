## FontSpector report

fontspector version: 1.9.1






## Check results




<details><summary>[1] fonts/variable</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Verify that specific names and specific combined names are unique within the family. (opentype/family/unique_names)</summary>
    <div>








- 🔥 **FAIL** Missing or non-array config key 'unique_name_ids' for opentype/family/unique_names. [code: invalid-config]
  
  

</div>
</details>


</div>
</details>


<details><summary>[15] fonts/variable/NevilleCANARY[wght].ttf</summary>
<div>


<details>
    <summary>⚠️ <b>WARN</b> Check that OS/2 fsSelection WWS bit is set correctly. (opentype/fsselection_wws)</summary>
    <div>








- ⚠️ **WARN** OS/2 fsSelection WWS bit is not set, and the font does not have name IDs 21/22 (WWS Family/Subfamily). If the font's naming is WWS-conformant, the WWS bit should be set. [code: no-wws-without-wws-names]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check if each glyph has the recommended amount of contours. (contour_count)</summary>
    <div>








- ⚠️ **WARN** This check inspects the glyph outlines and detects the total number of contours in each of them. The expected values are
     inferred from the typical amounts of contours observed in a
     large collection of reference font families. The divergences
     listed below may simply indicate a significantly different
     design on some of your glyphs. On the other hand, some of these
     may flag actual bugs in the font such as glyphs mapped to an
     incorrect codepoint. Please consider reviewing the design and
     codepoint assignment of these to make sure they are correct.


    The following glyphs do not have the recommended number of contours:
* uni0D95 (U+0D95): found 2, expected one of: [3, 4]
* uni0D9E (U+0D9E): found 1, expected one of: [2, 3, 4]
* uni0D9F (U+0D9F): found 2, expected one of: [1, 3, 5]
* uni0DF4 (U+0DF4): found 5, expected one of: [1, 13] [code: contour-count]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Does GPOS table have kerning information? (gpos_kerning_info)</summary>
    <div>








- ⚠️ **WARN** GPOS table lacks kerning information. [code: lacks-kern-info]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Detect any interpolation issues in the font. (interpolation_issues)</summary>
    <div>








- ⚠️ **WARN** Interpolation issue in kha_rephasinh: Wrong start point: contour 4 should start at 23 in wght=700 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in kha_rephasinh: Contour 4 becomes underweight in wght=700 compared to default [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in ca_rephasinh: Contour 3 becomes underweight in wght=700 compared to default [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in ma_rephasinh: Contour 4 becomes underweight in wght=700 compared to default [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in va_rephasinh: Contour 3 becomes underweight in wght=700 compared to default [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in EMPTY: Contour 0 becomes underweight in wght=700 compared to default [code: interpolation-issue]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure variable fonts include an avar table. (mandatory_avar_table)</summary>
    <div>








- ⚠️ **WARN** The font does not include an avar table.  If the progression rates of axes is linear and no user-mapping is expected, this is fine, and this check can be ignored or excluded. [code: missing-avar]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check math signs have the same width. (math_signs_width)</summary>
    <div>








- ⚠️ **WARN** The most common width is 363 among a set of 2  math glyphs.
The following math glyphs have a different width, though:
width=697: plus [code: width-outliers]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure indic fonts have the Indian Rupee Sign glyph. (rupee)</summary>
    <div>








- ⚠️ **WARN** Font is missing the Indian Rupee Sign glyph. Please add a glyph for Indian Rupee Sign (₹) at codepoint U+20B9. (Overriden: Sinhala fonts: U+20B9 is optional (Sri Lanka writes රු / Rs)) [code: missing-rupee]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check font contains no unreachable glyphs (unreachable_glyphs)</summary>
    <div>








- ⚠️ **WARN** The following glyphs could not be reached by codepoint or substitution rules:

* nThasinh.alt
* ttTthasinh.alt
* usignsinh.alt
* uusignsinh.alt
* nyjsinh
* tthsinh.alt
* tthIsinh.alt
* tthIsinh.alt2
* hIsinh.alt
* tthIisinh.alt
* dVIisinh.alt
* gUsinh.alt
* nngUsinh.alt
* chUsinh.alt
* jUsinh.alt
* jnyUsinh.alt
* nyjUsinh.alt
* ddhUusinh.alt
* yUusinh.alt
* nDRasinh
* jRsinh.alt
* cRIsinh.alt
* yasign_usignsinh.alt
* mooniakpushpalksymbol
* pushpalksymbol
* wipfontnotelksymbol
* NULL [code: unreachable-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure variable fonts have relatively consistent sidebearings. (suspicious_sidebearings)</summary>
    <div>








- ⚠️ **WARN** Glyph "usignsinh.alt" has suspiciously high variation (z-score 12.64) in right sidebearings at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-rsb-variation]
  
  


- ⚠️ **WARN** Glyph "uusignsinh.alt" has suspiciously high variation (z-score 11.59) in right sidebearings at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-rsb-variation]
  
  


- ⚠️ **WARN** Glyph "uni0DF4" has suspiciously high variation (z-score 12.41) in right sidebearings at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-rsb-variation]
  
  


- ⚠️ **WARN** Glyph "uusignsinh.alt" has suspiciously high variation (z-score 10.26) in advance widths at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-aw-variation]
  
  


- ⚠️ **WARN** Glyph "uni0DF4" has suspiciously high variation (z-score 10.98) in advance widths at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-aw-variation]
  
  


- ⚠️ **WARN** Glyph "usignsinh.alt" has suspiciously high variation (z-score 11.11) in advance widths at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-aw-variation]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure font has overlaps bit set correctly. (overlaps_bit)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlaps but the overlaps bit is not set:
* nyRasinh
* ma_rephasinh
* nyIisinh
* ndUsinh
* bhIsinh
* rAesinh
* bhRIsinh
* ghRsinh
* nyUsinh
* nysinh
* nDUsinh
* kRIsinh
* nnddUsinh
* nyIsinh
* ghRIsinh
* tRsinh
* bha_rephasinh
* daae._csinh
* uni0DB7 (U+0DB7)
* uni0D9E (U+0D9E)
* bhRsinh
* nyaa_virama._csinh
* uni0DA4 (U+0DA4)
* bhRasinh
* bhsinh
* uni0D8D (U+0D8D)
* uni0D8E (U+0D8E)
* jnyUsinh
* bhUusinh
* bhRIisinh
* va_rephasinh
* pushpalksymbol
* bhIisinh
* kha_rephasinh
* nyaa._csinh
* ca_rephasinh
* asterisk (U+002A)
* ngsinh
* nIisinh [code: no-overlaps-bit]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check font follows the Google Fonts vertical metric schema (googlefonts/vertical_metrics)</summary>
    <div>








- ⚠️ **WARN** We recommend the absolute sum of the hhea metrics should be between 1.2-1.5x of the font's upm. This font has 1.576x (1576) (Overriden: line height is a design choice for Mooniak display faces) [code: bad-hhea-range]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure fonts have ScriptLangTags declared on the 'meta' table. (googlefonts/meta/script_lang_tags)</summary>
    <div>








- ⚠️ **WARN** This font file does not have a 'meta' table. [code: lacks-meta-table]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check the direction of the outermost contour in each glyph (outline_direction)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have a counter-clockwise outer contour:

* .notdef has a counter-clockwise outer contour
* uni0D8F (U+0D8F) has a counter-clockwise outer contour
* uni0D90 (U+0D90) has a counter-clockwise outer contour
* uni0D90 (U+0D90) has a counter-clockwise outer contour
* nThasinh.alt has a counter-clockwise outer contour
* ttsinh has a counter-clockwise outer contour
* ddsinh has a counter-clockwise outer contour
* dhsinh has a counter-clockwise outer contour
* vsinh has a counter-clockwise outer contour
* dVIisinh.alt has a counter-clockwise outer contour
* lUsinh has a counter-clockwise outer contour
* ttTthUsinh has a counter-clockwise outer contour
* lUusinh has a counter-clockwise outer contour
* ttTthUusinh has a counter-clockwise outer contour
* jhRasinh has a counter-clockwise outer contour
* EMPTY (U+E3A2) has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* pushpalksymbol has a counter-clockwise outer contour
* one (U+0031) has a counter-clockwise outer contour
* uni200C (U+200C) has a counter-clockwise outer contour
* uni200D (U+200D) has a counter-clockwise outer contour [code: ccw-outer-contour]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check there are no overlapping path segments (overlapping_path_segments)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlapping path segments:

* uni0DAB (U+0DAB): Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* tVasinh: Quad(QuadBez { p0: (806.0, 448.0), p1: (806.0, 448.0), p2: (806.0, 448.0) }) has the same coordinates as a previous segment.
* nnsinh: Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* nnsinh: Quad(QuadBez { p0: (89.0, 158.0), p1: (89.0, 158.0), p2: (89.0, 158.0) }) has the same coordinates as a previous segment.
* nnUsinh: Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* nnUsinh: Quad(QuadBez { p0: (89.0, 158.0), p1: (89.0, 158.0), p2: (89.0, 158.0) }) has the same coordinates as a previous segment.
* ttTthUsinh: Quad(QuadBez { p0: (514.0, 234.0), p1: (514.0, 234.0), p2: (514.0, 234.0) }) has the same coordinates as a previous segment.
* nnUusinh: Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* nnUusinh: Quad(QuadBez { p0: (89.0, 158.0), p1: (89.0, 158.0), p2: (89.0, 158.0) }) has the same coordinates as a previous segment.
* nyaa_virama._csinh: Quad(QuadBez { p0: (223.0, 261.0), p1: (223.0, 261.0), p2: (223.0, 261.0) }) has the same coordinates as a previous segment. [code: overlapping-path-segments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure dotted circle glyph is present and can attach marks. (dotted_circle)</summary>
    <div>








- ⚠️ **WARN** No dotted circle glyph present [code: missing-dotted-circle]
  
  

</div>
</details>


</div>
</details>






### Summary

| 🔥 FAIL | ⚠️ WARN | ℹ️ INFO | ✅ PASS | ⏩ SKIP | 
| ---|---|---|---|---|
| 1 | 25 | 13 | 93 | 35 | 
| 1% | 15% | 8% | 56% | 21% | 



