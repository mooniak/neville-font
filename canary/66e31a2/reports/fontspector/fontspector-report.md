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








- ⚠️ **WARN** Interpolation issue in uni0D9B: Kink in contour 1 at node 132 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in chIisinh: Kink in contour 1 at node 184 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in khUsinh: Kink in contour 0 at node 85 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in nngUsinh: Kink in contour 0 at node 14 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in khUusinh: Kink in contour 0 at node 79 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in rAesinh: Kink in contour 0 at node 53 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in khRasinh: Kink in contour 0 at node 54 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in kha_rephasinh: Wrong start point: contour 0 should start at 6 in wght=700 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in kha_rephasinh: Kink in contour 4 at node 150 [code: interpolation-issue]
  
  


- ⚠️ **WARN** Interpolation issue in va_rephasinh: Wrong start point: contour 0 should start at 7 in wght=700 [code: interpolation-issue]
  
  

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








- ⚠️ **WARN** The most common width is 697 among a set of 2  math glyphs.
The following math glyphs have a different width, though:
width=363: equal [code: width-outliers]
  
  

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








- ⚠️ **WARN** Glyph "usignsinh.alt" has suspiciously high variation (z-score 12.54) in right sidebearings at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-rsb-variation]
  
  


- ⚠️ **WARN** Glyph "uni0DF4" has suspiciously high variation (z-score 12.42) in right sidebearings at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-rsb-variation]
  
  


- ⚠️ **WARN** Glyph "uusignsinh.alt" has suspiciously high variation (z-score 11.61) in right sidebearings at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-rsb-variation]
  
  


- ⚠️ **WARN** Glyph "uusignsinh.alt" has suspiciously high variation (z-score 10.40) in advance widths at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-aw-variation]
  
  


- ⚠️ **WARN** Glyph "usignsinh.alt" has suspiciously high variation (z-score 11.53) in advance widths at locations:
    wght=300.00
    wght=499.99
    wght=600.01
    wght=700.00 [code: large-aw-variation]
  
  


- ⚠️ **WARN** Glyph "uni0DF4" has suspiciously high variation (z-score 11.33) in advance widths at locations:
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
* uni0D8E (U+0D8E)
* daae._csinh
* nyaa_virama._csinh
* bhsinh
* tthIsinh.alt2
* tRasinh
* nna_rephasinh
* pUsinh
* mbIsinh
* dVsinh
* jRIisinh
* thIsinh
* bhUsinh
* jRsinh.alt
* gDhasinh
* yIisinh
* uni0D8B (U+0D8B)
* dDhIsinh
* jnyIisinh
* nDhIsinh
* uni0DA1 (U+0DA1)
* ddhsinh
* ka_rephasinh
* tIisinh
* tRIsinh
* tthIsinh
* yasign_usignsinh
* bIisinh
* jhIsinh
* phIisinh
* kUsinh
* nThUsinh
* tVUusinh
* ja_rephasinh
* uni0D93 (U+0D93)
* bhRIsinh
* tta_rephasinh
* kSsIisinh
* ya_rephasinh
* gRIsinh
* nUsinh
* jnysinh
* ddIisinh
* shUusinh
* jRsinh
* nsinh
* bIsinh
* tUusinh
* ghRIisinh
* yasign_rephasinh
* hRIisinh
* uni0D9A (U+0D9A)
* nngsinh
* ddhUusinh
* ddRIsinh
* dae._csinh
* rsinh
* shsinh
* nngUsinh.alt
* nDRIsinh
* uni0DAA (U+0DAA)
* kSssinh
* tThasinh
* kIisinh
* nDhUsinh
* bsinh
* ghRsinh
* sRIisinh
* uni0D8D (U+0D8D)
* uni0DB7 (U+0DB7)
* fRIsinh
* llsinh
* nyjUsinh
* vsinh
* phIsinh
* ddUusinh
* nThUusinh
* hRIsinh
* ttTthasinh.alt
* rUusinh
* phUsinh
* tVUsinh
* bha_rephasinh
* uni0DC3 (U+0DC3)
* nyIsinh
* uni0D9F (U+0D9F)
* tthIsinh.alt
* ghIsinh
* jhRasinh
* dvocalicrr._csinh
* sIsinh
* nngIsinh
* asterisk (U+002A)
* uni0DC4 (U+0DC4)
* dRIsinh
* nUusinh
* ssIisinh
* yasign_usignsinh.alt
* kVasinh
* nDaa._csinh
* ksinh
* jnyUsinh.alt
* dU_rephasinh
* nngIisinh
* ghIisinh
* bhIisinh
* ttUsinh
* uni0D95 (U+0D95)
* tVasinh
* phsinh
* ngsinh
* mbRsinh
* uni0DC1 (U+0DC1)
* uni0DA6 (U+0DA6)
* yasign_viramasinh
* nDIisinh
* chsinh
* uni0DB1 (U+0DB1)
* thIisinh
* ndUsinh
* nDUsinh
* pRsinh
* dda_rephasinh
* uni0DAD (U+0DAD)
* ttTthUsinh
* nyjIisinh
* tsinh
* dRsinh
* kRIisinh
* fsinh
* jsinh
* uni0D8C (U+0D8C)
* ssinh
* tthIisinh
* ghUsinh
* nyjUsinh.alt
* nnddUsinh
* hUsinh
* uni0DBA (U+0DBA)
* uni0DA3 (U+0DA3)
* nDhIisinh
* thUusinh
* llUusinh
* ghRasinh
* sRasinh
* vRsinh
* ndUusinh
* kVUusinh
* khRIisinh
* yasign_aasign_viramasinh
* kIsinh
* nDasinh
* ghsinh
* hIsinh
* lsinh
* cUsinh
* jnyUsinh
* mbRasinh
* dDhasinh
* uni0DA2 (U+0DA2)
* nysinh
* hsinh
* tThIsinh
* nnIisinh
* nnUsinh
* rAaesinh
* mRsinh
* thsinh
* nnddUusinh
* ttRIisinh
* ttRasinh
* sha_rephasinh
* khsinh
* shRasinh
* psinh
* bhIsinh
* nThIsinh
* jnyaa_virama._csinh
* nThIisinh
* daa_virama._csinh
* nyaa._csinh
* uni0D96 (U+0D96)
* tUsinh
* nyRasinh
* uni0DA4 (U+0DA4)
* ba_rephasinh
* ttRsinh
* jhIisinh
* vUsinh
* llUsinh
* fUsinh
* hIsinh.alt
* nIisinh
* nDRasinh
* gIisinh
* sRIsinh
* uni0D92 (U+0D92)
* hUusinh
* jnyIsinh
* ddha_rephasinh
* rAesinh
* jUsinh.alt
* jUsinh
* kVUsinh
* msinh
* nDIsinh
* gRIisinh
* bhRasinh
* jRIsinh
* tRIisinh
* jhUsinh
* uni0DDA (U+0DDA)
* thUsinh
* nVIisinh
* uni0D94 (U+0D94)
* nyjsinh
* jIsinh
* kSsIsinh
* uni0DAC (U+0DAC)
* dDhUsinh
* hRsinh
* ndsinh
* yUusinh
* dUsinh
* dhRIisinh
* ddhUusinh.alt
* dhRIsinh
* gha_rephasinh
* ttsinh
* nnUusinh
* tThIisinh
* tTha_rephasinh
* pushpalksymbol
* ndaae._csinh
* tVIsinh
* mbRIsinh
* tIsinh
* chUsinh
* uni0DD4 (U+0DD4)
* nnddIisinh
* daa._csinh
* uni0DCA (U+0DCA)
* bRsinh
* cRIsinh.alt
* khRsinh
* ha_rephasinh
* ddIsinh
* ndaa._csinh
* ghUusinh
* ma_rephasinh
* nnddsinh
* rIisinh
* jRasinh
* jhUusinh
* tthUusinh
* ca_rephasinh
* uni0D86 (U+0D86)
* bUsinh
* mbUsinh
* uni0DAB (U+0DAB)
* dVasinh
* uni0DB9 (U+0DB9)
* nVasinh
* ttTthasinh
* uni0DA5 (U+0DA5)
* jhsinh
* dsinh
* jIisinh
* chUsinh.alt
* nVUusinh
* ta_rephasinh
* sa_rephasinh
* bRIisinh
* dvocalicr._csinh
* uni0DA9 (U+0DA9)
* nIsinh
* ndaa_virama._csinh
* sUusinh
* mbIisinh
* kUusinh
* va_rephasinh
* kVsinh
* ndIsinh
* kVIisinh
* uni0D91 (U+0D91)
* tthsinh.alt
* tthIisinh.alt
* mUsinh
* rIsinh
* kSsUusinh
* shIisinh
* dDhUusinh
* ddRsinh
* cRIsinh
* ttRIsinh
* ghRIsinh
* ndIisinh
* bhRIisinh
* dha_rephasinh
* lIisinh
* uni0D9D (U+0D9D)
* uni0DF4 (U+0DF4)
* ysinh
* dhsinh
* nnIsinh
* jnyaa._csinh
* dDhIisinh
* tthsinh
* ttTthUusinh
* kha_rephasinh
* uni0D9E (U+0D9E)
* kRasinh
* ddsinh
* nyjIsinh
* nThasinh
* hIisinh
* chIisinh
* uni0D87 (U+0D87)
* khRIsinh
* shRsinh
* csinh
* uni0DB3 (U+0DB3)
* mRIisinh
* uni0DD8 (U+0DD8)
* nVIsinh
* uni0DA8 (U+0DA8)
* dhUsinh
* mUusinh
* nnsinh
* sIisinh
* nDUusinh
* kRIsinh
* khRasinh
* ddRIisinh
* shRIisinh
* ssRIisinh
* shIsinh
* kRsinh
* nyIisinh
* tVIisinh
* sRsinh
* dRaa_virama._csinh
* nDhasinh
* nngUsinh
* fRsinh
* tthUsinh
* uni0DAE (U+0DAE)
* yUusinh.alt
* shRIsinh
* kVIsinh
* ddUsinh
* tThUsinh
* nThasinh.alt
* nyUsinh
* vRasinh
* hRasinh
* khUsinh
* dhRsinh
* uni0DF2 (U+0DF2)
* kSsasinh
* sUsinh
* tVa_rephasinh
* mbRIisinh
* kSsUsinh
* bhRsinh
* shUsinh
* uni0D90 (U+0D90)
* bhUusinh
* ddRasinh
* fRasinh
* tRsinh
* yasign_iisignsinh
* tThUusinh
* nDRIisinh
* nVUsinh
* uni0D85 (U+0D85)
* uni0D88 (U+0D88)
* mbsinh
* chIsinh
* nnddIsinh
* ssUsinh
* mbUusinh
* gRasinh
* bRIsinh
* ndae._csinh [code: no-overlaps-bit]
  
  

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

* uni0D91 (U+0D91): Quad(QuadBez { p0: (289.0, 386.0), p1: (289.0, 386.0), p2: (289.0, 386.0) }) has the same coordinates as a previous segment.
* uni0D93 (U+0D93): Quad(QuadBez { p0: (828.0, 386.0), p1: (828.0, 386.0), p2: (828.0, 386.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (358.0, 427.0), p1: (358.0, 427.0), p2: (358.0, 427.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (361.0, 427.0), p1: (361.0, 427.0), p2: (361.0, 427.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (362.0, 427.0), p1: (362.0, 427.0), p2: (362.0, 427.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (363.0, 427.0), p1: (363.0, 427.0), p2: (363.0, 427.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (367.0, 429.0), p1: (367.0, 429.0), p2: (367.0, 429.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (367.0, 429.0), p1: (367.0, 429.0), p2: (367.0, 429.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (367.0, 429.0), p1: (367.0, 429.0), p2: (367.0, 429.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (368.0, 430.0), p1: (368.0, 430.0), p2: (368.0, 430.0) }) has the same coordinates as a previous segment.
* uni0D9E (U+0D9E): Quad(QuadBez { p0: (368.0, 430.0), p1: (368.0, 430.0), p2: (368.0, 430.0) }) has the same coordinates as a previous segment.
* uni0DA0 (U+0DA0): Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* uni0DAB (U+0DAB): Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* uni0DAC (U+0DAC): Quad(QuadBez { p0: (240.0, -1.0), p1: (240.0, -1.0), p2: (240.0, -1.0) }) has the same coordinates as a previous segment.
* uni0DB1 (U+0DB1): Quad(QuadBez { p0: (265.0, 423.0), p1: (265.0, 423.0), p2: (265.0, 423.0) }) has the same coordinates as a previous segment.
* uni0DB7 (U+0DB7): Quad(QuadBez { p0: (9.0, 389.0), p1: (9.0, 389.0), p2: (9.0, 389.0) }) has the same coordinates as a previous segment.
* uni0DC0 (U+0DC0): Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* tVasinh: Quad(QuadBez { p0: (806.0, 448.0), p1: (806.0, 448.0), p2: (806.0, 448.0) }) has the same coordinates as a previous segment.
* dDhasinh: Quad(QuadBez { p0: (445.0, 431.0), p1: (445.0, 431.0), p2: (445.0, 431.0) }) has the same coordinates as a previous segment.
* uni0DDE (U+0DDE): Quad(QuadBez { p0: (762.0, 485.0), p1: (762.0, 485.0), p2: (762.0, 485.0) }) has the same coordinates as a previous segment.
* uni0DF3 (U+0DF3): Quad(QuadBez { p0: (168.0, 485.0), p1: (168.0, 485.0), p2: (168.0, 485.0) }) has the same coordinates as a previous segment.
* uni0DDF (U+0DDF): Quad(QuadBez { p0: (168.0, 485.0), p1: (168.0, 485.0), p2: (168.0, 485.0) }) has the same coordinates as a previous segment.
* chsinh: Quad(QuadBez { p0: (428.0, 379.0), p1: (428.0, 379.0), p2: (428.0, 379.0) }) has the same coordinates as a previous segment.
* nnsinh: Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* nnddsinh: Quad(QuadBez { p0: (495.0, 96.0), p1: (495.0, 96.0), p2: (495.0, 96.0) }) has the same coordinates as a previous segment.
* nnddsinh: Quad(QuadBez { p0: (495.0, 96.0), p1: (495.0, 96.0), p2: (495.0, 95.5) }) has the same coordinates as a previous segment.
* nsinh: Quad(QuadBez { p0: (263.0, 421.0), p1: (263.0, 421.0), p2: (263.0, 421.0) }) has the same coordinates as a previous segment.
* vsinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* cIsinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* chIsinh: Quad(QuadBez { p0: (428.0, 379.0), p1: (428.0, 379.0), p2: (428.0, 379.0) }) has the same coordinates as a previous segment.
* nnddIsinh: Quad(QuadBez { p0: (501.0, 96.0), p1: (501.0, 96.0), p2: (501.0, 96.0) }) has the same coordinates as a previous segment.
* phIsinh: Quad(QuadBez { p0: (450.0, 466.0), p1: (450.0, 466.0), p2: (450.0, 466.0) }) has the same coordinates as a previous segment.
* phIsinh: Quad(QuadBez { p0: (176.0, 651.0), p1: (176.0, 651.0), p2: (176.0, 651.0) }) has the same coordinates as a previous segment.
* vIsinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* cIisinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* chIisinh: Quad(QuadBez { p0: (428.0, 379.0), p1: (428.0, 379.0), p2: (428.0, 379.0) }) has the same coordinates as a previous segment.
* nnddIisinh: Quad(QuadBez { p0: (499.0, 96.0), p1: (499.0, 96.0), p2: (499.0, 96.0) }) has the same coordinates as a previous segment.
* nnddIisinh: Quad(QuadBez { p0: (499.0, 96.0), p1: (499.0, 96.0), p2: (499.0, 95.5) }) has the same coordinates as a previous segment.
* vIisinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* nDIisinh: Quad(QuadBez { p0: (715.0, 460.0), p1: (715.0, 460.0), p2: (715.0, 460.0) }) has the same coordinates as a previous segment.
* nnUsinh: Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* nnddUsinh: Quad(QuadBez { p0: (509.0, 85.0), p1: (509.0, 85.0), p2: (509.0, 85.0) }) has the same coordinates as a previous segment.
* nUsinh: Quad(QuadBez { p0: (265.0, 423.0), p1: (265.0, 423.0), p2: (265.0, 423.0) }) has the same coordinates as a previous segment.
* bhUsinh: Quad(QuadBez { p0: (194.0, 484.0), p1: (194.0, 484.0), p2: (194.0, 484.0) }) has the same coordinates as a previous segment.
* lUsinh: Quad(QuadBez { p0: (392.0, 540.0), p1: (392.0, 540.0), p2: (392.0, 540.0) }) has the same coordinates as a previous segment.
* ttTthUsinh: Quad(QuadBez { p0: (514.0, 235.0), p1: (514.0, 235.0), p2: (514.0, 235.0) }) has the same coordinates as a previous segment.
* cUusinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* nnUusinh: Quad(QuadBez { p0: (847.0, 307.0), p1: (847.0, 307.0), p2: (847.0, 307.0) }) has the same coordinates as a previous segment.
* nnUusinh: Quad(QuadBez { p0: (721.0, 264.0), p1: (721.0, 264.0), p2: (721.0, 264.0) }) has the same coordinates as a previous segment.
* nnddUusinh: Quad(QuadBez { p0: (509.0, 85.0), p1: (509.0, 85.0), p2: (509.0, 85.0) }) has the same coordinates as a previous segment.
* nUusinh: Quad(QuadBez { p0: (265.0, 423.0), p1: (265.0, 423.0), p2: (265.0, 423.0) }) has the same coordinates as a previous segment.
* lUusinh: Quad(QuadBez { p0: (392.0, 540.0), p1: (392.0, 540.0), p2: (392.0, 540.0) }) has the same coordinates as a previous segment.
* vUusinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* hUusinh: Quad(QuadBez { p0: (194.0, 484.0), p1: (194.0, 484.0), p2: (194.0, 484.0) }) has the same coordinates as a previous segment.
* kSsUusinh: Quad(QuadBez { p0: (190.0, 497.0), p1: (190.0, 497.0), p2: (190.0, 497.0) }) has the same coordinates as a previous segment.
* kVUusinh: Quad(QuadBez { p0: (190.0, 497.0), p1: (190.0, 497.0), p2: (190.0, 497.0) }) has the same coordinates as a previous segment.
* nDRIsinh: Quad(QuadBez { p0: (262.0, 432.0), p1: (262.0, 432.0), p2: (262.0, 432.0) }) has the same coordinates as a previous segment.
* kha_rephasinh: Quad(QuadBez { p0: (338.0, 726.0), p1: (338.0, 726.0), p2: (338.0, 726.0) }) has the same coordinates as a previous segment.
* ga_rephasinh: Quad(QuadBez { p0: (374.0, 630.0), p1: (374.0, 630.0), p2: (374.0, 630.0) }) has the same coordinates as a previous segment.
* ca_rephasinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* bha_rephasinh: Quad(QuadBez { p0: (9.0, 389.0), p1: (9.0, 389.0), p2: (9.0, 389.0) }) has the same coordinates as a previous segment.
* va_rephasinh: Quad(QuadBez { p0: (176.0, 508.0), p1: (176.0, 508.0), p2: (176.0, 508.0) }) has the same coordinates as a previous segment.
* zero (U+0030): Quad(QuadBez { p0: (284.0, 627.0), p1: (284.0, 627.0), p2: (284.0, 627.0) }) has the same coordinates as a previous segment. [code: overlapping-path-segments]
  
  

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
| 1 | 29 | 13 | 93 | 35 | 
| 1% | 17% | 8% | 54% | 20% | 



