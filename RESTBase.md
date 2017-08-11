We ``get_rest`` results from https://en.wikipedia.org/api/rest_v1/

We are currently working on improving RESTBase access in issue [#67](https://github.com/siznax/wptools/issues/67)

Previous notes...

    /page/mobile-text/ => OK for lead HTML
        json["sections"][0]["items"]
        - ignore hatnote
        - prune references
        - prune IPA audio
    
    /page/mobile-sections-lead/ => NOPE
        json["sections"][0]["text"]
        - first paragraph, followed by Infobox, lead section remainder
        - needs parsing to extract lead paragraphs
    
    /page/summary/ => NOPE
        json["extract"]
        - first few sentences of plain text (truncated lead)
        + close to Google text


