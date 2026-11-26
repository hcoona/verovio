## What changed

Fix `Att::LinewidthToStr` (`libmei/addons/att.cpp`) to call `LinewidthtermToStr(data.GetLineWithTerm())` instead of assigning the `data_LINEWIDTHTERM` enum byte directly to `std::string`.

Previously, `narrow`, `medium`, and `wide` values on `@lwidth` / `@width` / `@slur.lwidth` / `@tie.lwidth` were serialized as XML character references `&#01;`, `&#02;`, and `&#03;` in MEI output.

## Affected stage

- [x] Verovio rendering (SVG, MIDI, timemap, etc.)
- [ ] MusicXML import
- [ ] Other (specify)

*(MEI export / round-trip serialization.)*

## Minimal example

Formatted with `verovio -r data -f mei -t mei --output-indent 3 --remove-ids`:

<details>
<summary>Minimal MEI input (<code>lwidth-term-roundtrip.mei</code>)</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://music-encoding.org/schema/dev/mei-all.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<?xml-model href="https://music-encoding.org/schema/dev/mei-all.rng" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<mei xmlns="http://www.music-encoding.org/ns/mei" meiversion="6.0-dev">
   <meiHead>
      <fileDesc>
         <titleStmt>
            <title>Line width term round-trip</title>
         </titleStmt>
         <pubStmt />
      </fileDesc>
   </meiHead>
   <music>
      <body>
         <mdiv>
            <score>
               <scoreDef>
                  <staffGrp>
                     <staffDef n="1" lines="5" clef.shape="G" clef.line="2" />
                  </staffGrp>
               </scoreDef>
               <section>
                  <measure n="1">
                     <staff n="1">
                        <layer n="1">
                           <note xml:id="n1" dur="2" oct="4" pname="c" />
                           <note xml:id="n2" dur="2" oct="4" pname="e" />
                        </layer>
                     </staff>
                     <bracketSpan staff="1" startid="#n1" endid="#n2" lform="dashed" lwidth="narrow" />
                     <octave staff="1" startid="#n1" endid="#n2" lform="dashed" lwidth="medium" dis="8" dis.place="above" />
                     <gliss staff="1" startid="#n1" endid="#n2" lwidth="wide" />
                  </measure>
               </section>
            </score>
         </mdiv>
      </body>
   </music>
</mei>
```

</details>

## Before and after

Using `verovio -r data -f mei -t mei --output-indent 3 --remove-ids` on `lwidth-term-roundtrip.mei`:

- **Before** (`develop` `f57403e4b`):
```xml
<bracketSpan staff="1" startid="#n1" endid="#n2" lform="dashed" lwidth="&#01;" />
<octave staff="1" startid="#n1" endid="#n2" lform="dashed" lwidth="&#02;" dis="8" dis.place="above" />
<gliss staff="1" startid="#n1" endid="#n2" lwidth="&#03;" />
```

- **After** (`fix/att-linewidth-to-str` `790b10996`):
```xml
<bracketSpan staff="1" startid="#n1" endid="#n2" lform="dashed" lwidth="narrow" />
<octave staff="1" startid="#n1" endid="#n2" lform="dashed" lwidth="medium" dis="8" dis.place="above" />
<gliss staff="1" startid="#n1" endid="#n2" lwidth="wide" />
```

## Verification and test suite

- Base revision: `f57403e4b` (`rism-digital/verovio:develop`)
- PR revision: `790b10996` (`hcoona/verovio:fix/att-linewidth-to-str`)
- Verified round-trip MEI output and SVG rendering smoke test (`verovio -r data -t svg`) on the formatted example.
- Checked formatting with `clang-format` 22 (`--dry-run --Werror`).
- AI disclosure: Model `gemini-4-hydrogen`, harness `GitHub Copilot CLI 1.0.118`, MCPs: none; manually reviewed.

## CLA

Signed and submitted the RISM Contributor License Agreement (and this fix is 1 line of code).
