There are a number of SBS-specific extensions to DTBook for which we need to find an alternative in EPUB 3. I will create a table here with the mapping and we can discuss the problematic ones.

- [ ] `span[@class='answer']`
- [ ] `span[@class='answer_1']`
- [ ] `span[@class='box']`
- [ ] `@brl:class`
- [ ] `a[@class='pageref']`
- [ ] `brl:homograph`
- [ ] `brl:v-form`
- [ ] `brl:num[@role=...]`
- [ ] `brl:place`
- [ ] `brl:select`, `brl:when-braille`, `brl:literal[@brl:grade=...]`, `brl:otherwise`
- [ ] `brl:emph`
- [ ] `brl:running-line`
- [ ] `brl:toc-line`
- [x] `brl:volume[@brl:grade=...]`
- [ ] `@brl:accents`
- [ ] `brl:computer`
- [ ] `brl:date`
- [ ] `brl:time`
- [ ] `brl:name`

Metadata elements:
- [ ] `meta[@name='prod:series']`
- [ ] `meta[@name='prod:seriesNumber']`

<table>
<tr>
<th>DTBook</th>
<th>EPUB 3</th>
</tr>
<tr>
<td><code>span[@class='answer']</code></td>
<td>
<p><b>proposal</b>: <code>span[@epub:type='<a href="https://idpf.github.io/epub-vocabs/structure/#answer">answer</a>']</code></p>
<p>The <a href="http://nlbdev.github.io/nordic-epub3-dtbook-migrator/resources/2014-31_-_EPUB_3_Requirements_2015-1_rev-01.pdf">Nordic guidelines</a> use "class"</p>
</td>
</tr>
<tr>
<td><code>span[@class='answer_1']</code></td>
<td>
<p><b>proposal</b>: <code>span[@epub:type='nordic:answer_1']</code></p>
<p>"nordic:" prefix because <code>answer_1</code> not in <a href="https://idpf.github.io/epub-vocabs/structure">default</a> or <a href="http://www.daisy.org/z3998/2012/vocab/structure">z3998</a> vocab</p>
<p>Jostein currently converts to <code>span[@class='answer_1']</code>, and this is also what the <a href="http://nlbdev.github.io/nordic-epub3-dtbook-migrator/resources/2014-31_-_EPUB_3_Requirements_2015-1_rev-01.pdf">Nordic guidelines</a> say.</p>
</td>
</tr>
<tr>
<td><code>span[@class='box']</code></td>
<td>
<p><b>proposal</b>: <code>span[@epub:type='nordic:box']</code></p>
<p>"nordic:" prefix because <code>box</code> not in <a href="https://idpf.github.io/epub-vocabs/structure">default</a> or <a href="http://www.daisy.org/z3998/2012/vocab/structure">z3998</a> vocab</p>
<p>Jostein currently converts to <code>span[@class='box']</code>, and this is also what the <a href="http://nlbdev.github.io/nordic-epub3-dtbook-migrator/resources/2014-31_-_EPUB_3_Requirements_2015-1_rev-01.pdf">Nordic guidelines</a> say.</p>
</td>
</tr>
<tr>
<td><code>@brl:class</code></td>
<td>
<p><b>currently works</b>: <code>@brl:class</code></p>
<p><b>proposal</b>: <code>@class</code></p>
<p>only used for SBSForm at the moment?</p>
<p>prefix classes with "braille-" or "brl-"?</p>
</td>
</tr>
<tr>
<td><code>a[@class='pageref']</code></td>
<td>
<p><b>currently works</b>: <code>a[@class='pageref']</code></p>
<p><b>proposal</b>: <code>a[@epub:type='sbs:pageref']</code></p>
<p>"epub:type" because this is semantics</p>
<p>"sbs:" prefix because nothing similar in <a href="https://idpf.github.io/epub-vocabs/structure">default</a> or <a href="http://www.daisy.org/z3998/2012/vocab/structure">z3998</a> vocab</p>
</td>
</tr>
<tr>
<td><code>brl:homograph</code></td>
<td>
<p><b>currently works</b>: <code>brl:homograph</code></p>
<p><b>proposal</b>: <code>span[@epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#homograph">z3998:homograph</a>']</code></p>
</td>
</tr>
<tr>
<td><code>brl:v-form</code></td>
<td>
<p><b>currently works</b>: <code>brl:v-form</code></p>
<p><b>proposal</b>: <code>span[@epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#v-form">z3998:v-form</a>']</code></p>
</td>
</tr>
<tr>
<td>
<p><code>brl:num[@role=...]</code></p>
<code>@role</code>:
<ul>
<li>cardinal</li>
<li>roman</li>
<li>fraction</li>
<li>mixed</li>
<li>isbn</li>
<li>phone</li>
<li>measure</li>
</ul>
</td>
<td>
<p><b>currently works</b>: <code>brl:num</code></p>
<p><b>proposal</b>:</p>
<ul>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#cardinal">z3998:cardinal</a>']</code></li>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#roman">z3998:roman</a>']</code></li>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#fraction">z3998:fraction</a>']</code></li>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#mixed">z3998:mixed</a>']</code></li>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#isbn">z3998:isbn</a>']</code></li>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#phone">z3998:phone</a>']</code></li>
<li><code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#measure">z3998:measure</a>']</code></li>
</ul>
</td>
</tr>
<tr>
<td><code>brl:place</code></td>
<td>
<p><b>currently works</b>: <code>brl:place</code></p>
<p><b>proposal</b>: <code>span[epub:type='<a href="http://www.daisy.org/z3998/2012/vocab/structure/#place">z3998:place</a>']</code></p>
</td>
</tr>
<tr>
<td><code>brl:select</code>, <code>brl:when-braille</code>, <code>brl:literal[@brl:grade=...]</code>, <code>brl:otherwise</code></td>
<td>
<p><b>currently works</b>: <code>brl:select</code>, <code>brl:when-braille</code>, <code>brl:literal</code>, <code>brl:otherwise</code></p>
<p><b>proposal</b>: ?</p>
<p>Something similar in EPUB is the <a href="http://www.idpf.org/epub/30/spec/epub30-contentdocs.html#elemdef-switch"><code>switch</code></a> element, but I'm not sure it is suitable for our use case. All child elements must be alternate representations of the same content: OK. The switching is done based on namespaces: not quite OK. We're looking more for something that switches based on the target medium (print or braille). In addition we need to switch based on a transcription parameter: the contraction grade (could be considered part of the target locale).</p>
<p>An EPUB feature that is aware of the target media is the multiple renditions feature (see the <a href="http://www.idpf.org/epub/renditions/multiple/#sec-3.4.1">rendition:media</a> attribute). But this is not suitable for a single-source publishing format.</p>
<p>Another option is CSS. CSS target medium aware. So we could just consider putting the alternatives in separate spans with custom CSS classes. However I'm not sure it is such a good idea to approach this issue as a simple styling matter. Also CSS is not target locale aware. In our specific case, we can do the switching based on the "contraction-grade" parameter in our style sheets, but these style sheets are not generally usable outside of our converter.</p>
<p>
DIAGRAM could be another option.
</p>
</td>
</tr>
<tr>
<td>
<p><code>brl:emph</code></p>
<p>(optional) <code>@brl:render</code> attribute:</p>
<ul>
<li>emph</li>
<li>singlequote</li>
<li>quote</li>
<li>ignore</li>
</ul>
<p>(optional) <code>@brl:continuation</code> attribute</p>
<p>(optional) <code>@class</code> attribute</p>
<p>attributes also allowed on <code>em</code> and <code>strong</code></p>
</td>
<td>
<p><b>currently works</b>: <code>brl:emph</code></p>
<p><b>proposal</b>: <code>em</code> or <code>strong</code></p>
<p><code>@class</code> attribute:</p>
<ul>
<li>emph</li>
<li>singlequote</li>
<li>quote</li>
<li>ignore</li>
</ul>
<p>or:</p>
<ul>
<li>brl-render-emph</li>
<li>brl-render-singlequote</li>
<li>brl-render-quote</li>
<li>brl-render-ignore</li>
</ul>
<p>"class" because this is styling</p>
<p>It's no problem to combine these classes with other custom classes (which is what the <code>@class</code> attribute in DTBook is for).
</p>
<p>
In order to support the difference between <code>em</code>/<code>strong</code> and <code>brl:emph</code> (which is used for other text styles such as capitalized, colored, underlined, etc.) in EPUB we can either call it <code>span</code>. Or we can use <code>em</code> with an additional class. The first option is more similar to the existing approach. The second option requires a bit of a new way of thinking (namely that in HTML5 <code>em</code> and <code>strong</code> can be used for other things than italic and bold styled text). Because the <code>brl:emph</code> element is not rendered in any special way in large print, the class could be called "lp-render-ignore", but maybe better would be to name it according to the style in the original print ("capitalized", "colored", etc.), or just a generic "non-italic" or something.
</p>
<p>How to replace <code>@brl:continuation</code>? We borrowed the <a href="http://www.daisy.org/z3998/2012/auth/cm/#z3998.continuation.attrib"><code>@continuation</code></a> attribute from ZedAI, but in EPUB there is only the <a href="http://www.daisy.org/z3998/2012/vocab/structure/#continuation"><code>z3998:continuation</code></a> epub:type. It can't hold IDREFS so how I don't see how it can be used?? So why don't we just use the <a href="http://www.daisy.org/z3998/2012/auth/cm/#z3998.continuation.attrib"><code>@continuation</code></a> attribute from ZedAI, like before, but call it <code>z3998:continuation</code> instead of <code>brl:continuation</code> from now on.
</p>
</td>
</tr>
<tr>
<td><code>brl:running-line</code></td>
<td>
<p><b>currently works</b>: <code>brl:running-line</code></p>
<p><b>proposal</b>: ?</p>
<p>Maybe the <code>@alt</code> attribute is an option? => but not allowed on <code>h1</code></p>
</td>
</tr>
<tr>
<td><code>brl:toc-line</code></td>
<td>
<p><b>currently works</b>: <code>brl:toc-line</code></p>
<p><b>proposal</b>: ?</p>
<p>Maybe the <code>@alt</code> attribute is an option? You can't have a running-line that is different from a toc-line but when would you have that situation? => but not allowed on <code>h1</code></p>
</td>
</tr>
<tr>
<td><code>brl:volume[@brl:grade=...]</code></td>
<td>
<p><b>proposal (currently works)</b>: <code>br[@class='braille-volume-break']</code>?</p>
<p>or <code>span</code>?</p>
<p>how to capture grade info?</p>
<ul>
<li><code>braille-volume-break-grade-0</code></li>
<li><code>braille-volume-break-grade-1</code></li>
<li><code>braille-volume-break-grade-2</code></li>
</ul>
<p>"class" rather than "epub:type" because this is styling. In CSS this is mapped to `volume-break-before: always`. Compare with <code>[@epub:type='<a href="https://idpf.github.io/epub-vocabs/structure/#pagebreak">pagebreak</a>']</code>. The difference is justifiable because "pagebreak" is used to denote page breaks in the original book, which is not completely the same as styling.</p>
</td>
</tr>
<tr>
<td>
<p><code>@brl:accents</code></code></p>
<ul>
<li>detailed</li>
<li>reduced</li>
</ul>
</td>
<td>
<p><b>currently works</b>: <code>@brl:accents</code></p>
<p><b>proposal</b>: <code>@class</code></p>
<ul>
<li><code>braille-accents-detailed</code></li>
<li><code>braille-accents-reduced</code></li>
</ul>
<p>Not really styling, but also not semantics; third category: "transcription hints". Since transcription hints have also been included in CSS (see e.g. <a href="http://braillespecs.github.io/braille-css/#the-text-transform-property">text-transform</a> property) I'm using "class".</p>
</td>
</tr>
<tr>
<td><code>brl:computer</code></td>
<td>
<p><b>currently works</b>: <code>brl:computer</code></p>
<p><b>proposal</b>: <code>span[@class='braille-computer']</code></p>
<p>TODO: need to rethink: probably <code>epub:type</code> is more appropriate here. E.g.: <code>sbs:computer-braille</code></p>
</td>
</tr>
<tr>
<td><code>brl:date</code></td>
<td>
<p><b>currently works</b>: <code>brl:date</code></p>
<p><b>proposal</b>: <code>span[@epub:type='<a href="http://dublincore.org/documents/2012/06/14/dcmi-terms/?v=elements#date">dc:date</a>']</code> or <code>span[@epub:type='<a href="http://dublincore.org/documents/2012/06/14/dcmi-terms/?v=terms#date">dcterms:date</a>']</code></p>
<p>If we want to make clear that this is really about a kind of number format used for a date (rather than a date of some event), we could alternatively create a <code>sbs:date</code>.</p>
</td>
</tr>
<tr>
<td><code>brl:time</code></td>
<td>
<p><b>currently works</b>: <code>brl:time</code></p>
<p><b>proposal</b>: ?</p>
<p>or create a <code>sbs:time</code></p>
</td>
</tr>
<tr>
<td><code>brl:name</code></td>
<td>
<p><b>currently works</b>: <code>brl:name</code></p>
<p><b>proposal</b>: <code>span[@epub:type='<a href="http://xmlns.com/foaf/spec/#term_name">foaf:name</a>']</code></p>
<p>or create a <code>sbs:name</code> (same reason as for <code>dc:date</code>)</p>
</td>
</tr>
<tr>
<td>
<p><code>meta[@name='prod:series']</code></p>
<ul>
<li><code>PPP</code></li>
<li><code>SJW</code></li>
</ul>
</td>
<td>
<p><b>proposal 1</b>: <code>&lt;meta property='nordic:series'&gt;PPP&lt;/meta&gt;</code></p>
<p>This would be a new entry in the "nordic" vocabulary.</p>
<p><b>proposal 2</b>: schema.org
<pre><code>&lt;meta id="x" property='<a href="http://schema.org/isPartOf">schema:isPartOf</a>'&gt;schema:isPartOf&lt;/meta&gt;
&lt;meta refines="#x" property='<a href="http://schema.org/identifier">schema:identifier</a>'&gt;PPP&lt;/meta&gt;</code></pre>
</p>
<p>There are some other interesting things in schema.org such as <a href="http://schema.org/BookSeries">BookSeries</a> and <a href="http://schema.org/PublicationIssue">PublicationIssue</a>.</p>
<p><b>proposal 3</b>: <code>&lt;meta property='sbs:series'&gt;PPP&lt;/meta&gt;</code></p>
<p>The "sbs" or "prod" prefix would have to be mapped to a URI.</p>
<p>This is the currently working solution, but with <code>prod:series</code>, where "prod" is mapped to "http://www.sbs.ch/prod/".</p>
<p><b>proposal 4</b>: <code>&lt;meta name='prod:series' content='PPP'/&gt;</code></p>
<p>According to the <a href="http://www.idpf.org/epub/30/spec/epub30-publications.html#sec-opf-meta-elem">EPUB spec</a> the meta element defined in <a href="http://www.idpf.org/epub/20/spec/OPF_2.0.1_draft.htm#Section2.2">OPF2</a> has been obsoleted but may still be included. (However I am not sure whether the "prod" would have to be mapped to a URI as well in this case.)</p>
</td>
</tr>
<tr>
<td><code>meta[@name='prod:seriesNumber']</code></td>
<td>
<p><b>proposal 1</b>: <code>&lt;meta property='nordic:seriesNumber'&gt;10&lt;/meta&gt;</code></p>
<p>This would be a new entry in the "nordic" vocabulary.</p>
<p><b>proposal 2</b>: <code>&lt;meta property='<a href="http://schema.org/position">schema:position</a>'&gt;10&lt;/meta&gt;</code>
</p>
<p>There are some other interesting things in schema.org such as <a href="http://schema.org/issueNumber">issueNumber</a>.</p>
<p><b>proposal 3</b>: <code>&lt;meta property='sbs:seriesNumber'&gt;10&lt;/meta&gt;</code></p>
<p>The "sbs" prefix would have to be mapped to a URI.</p>
<p>This is the currently working solution, but with <code>prod:seriesNumber</code>, where "prod" is mapped to "http://www.sbs.ch/prod/".</p>
<p><b>proposal 4</b>: <code>&lt;meta name='prod:seriesNumber' content='10'/&gt;</code></p>
<p>According to the <a href="http://www.idpf.org/epub/30/spec/epub30-publications.html#sec-opf-meta-elem">EPUB spec</a> the meta element defined in <a href="http://www.idpf.org/epub/20/spec/OPF_2.0.1_draft.htm#Section2.2">OPF2</a> has been obsoleted but may still be included. (However I am not sure whether the "prod" would have to be mapped to a URI as well in this case.)</p>
</td>
</tr>
</table>