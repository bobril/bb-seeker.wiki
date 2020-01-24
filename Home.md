# BBSeeker (a.k.a. Bobril Seeker )
(NOTE: currently only a RAW copy of internal wiki. Will be updated asap.)

<p>BBSeeker is a tool which allows searching bobril/bobwai components by their component ID, virtual DOM data or element attributes and returns their corresponding HTML element, data or attribuzes. It was created to allow QA Engineers to test Quadient Cloud solution.&nbsp;</p>

<h2>Distribution</h2>
<p>BBSeeker is distributed as typescript, javascript, Node.js package or NET Core C# code.</p>
<h2>Installation</h2>
<h3>Node.js package</h3>
<p>It was implemented by Přemysl Šulc and is being used by Quadient componentarists. For more info about distribution, support nad features please contact Přemysl&nbsp;Šulc.</p>
<p>If needed, all sources needed for the Node.Js package build are present in the BBSeeker repository&nbsp;<a href="https://github.com/bobril/bb-seeker/tree/master/BBSeeker/src/BBSeeker/ts/npmPackages/BBSeekerExtension">https://github.com/bobril/bb-seeker/tree/master/BBSeeker/src/BBSeeker/ts/npmPackages/BBSeekerExtension</a>.</p>
<h3>Autorunner Plugin</h3>
<p>see section Usage in browser:&nbsp;<a href="https://chrome.google.com/webstore/detail/bbseeker-autorunner/iomgbjbhkpokjdacbajpoiahgjnjeifh">BBSeeker - Chrome plugin</a></p>
<h2>Bobril ID and Bobril Inspector tool (Clouseau)</h2>
<p>Bobril component ID is the same for all components of the same type (i.e. in a way it is similar to CSS classes). Bobril ID is usually found inside &quot;component&quot; object inside bobril object in a Bobril virtual DOM.</p>
<p>The recommended tool for inspecting Bobril virtual DOM is&nbsp;<a href="https://chrome.google.com/webstore/search/bobril%20Clouseau">Clouseau</a> made by V. Kleštinec. It is available as a free Chrome extension from the Chrome Web Store.</p>
<p>Or you can clone sources from&nbsp;<a href="https://github.com/klesta490/bobril-clouseau">https://github.com/klesta490/bobril-clouseau</a>&nbsp;and add it as developer extension.</p>
<p>Usage is simple:</p>
<ol>
<li>Install the extension.</li>
<li>Hit F12 to open Dev tools.</li>
<li>Use &quot;select an element in the page&quot; tool to select any component.</li>
<li>Open Bobril tab (made available by the instaleld extension) and expand component node.</li></ol><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="b5bb4cb8-48bc-49ae-ab56-4633f398d111"><ac:rich-text-body>
<p><em>Only component root node has a component ID. In some cases some older or custom made components do not have a Bobril ID.</em></p></ac:rich-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="note" ac:schema-version="1" ac:macro-id="c84258d2-0c1b-43c1-8d0c-3b564651c9b6"><ac:parameter ac:name="title">Derived component id</ac:parameter><ac:rich-text-body>
<p>ID of component created by merging two other components (eg. by using b.createDerivedComponent) consists of their IDs joined with slash. Since slash is level separator at search expressions it cannot be used as a part of id so BBSeeker replaces it with dash.</p>
<p>Example:</p>
<p>ComponentBase has id &quot;base&quot; and we are creating component SpecificComponent derived from definition having id &quot;specific&quot; and from ComponentBase. ID of SpecificComponent will be &quot;base/specific&quot; and for BBSeeker it is searchable as a &quot;base-specific&quot;.</p></ac:rich-text-body></ac:structured-macro>
<h2>Usage in Browser</h2>
<p>Main part of the tool is written in TypeScript and compiled to JavaScript. Raw and minified JavaScript is included in <strong>js</strong> folder inside BBSeeker package.</p>
<ol>
<li>Firstly, you have to add BBSeeker to the browser:
<ol>
<li>It can be run directly in the browser console (copy&amp;paste&amp;Enter).</li>
<li>Other ways include saving it as a js snippet to a browser (e.g.&nbsp;<a href="https://developers.google.com/web/tools/chrome-devtools/debug/snippets/">snippets in Google Chrome</a>) which allows easier debugging.</li>
<li>Newly added third option is to use <a href="https://chrome.google.com/webstore/detail/bbseeker-autorunner/iomgbjbhkpokjdacbajpoiahgjnjeifh">BBSeeker AutoRunner extension</a> for Google Chrome which will auto-inject BBSeeker to webpages based on Bobril (rule for injection is &nbsp;&quot;window.b != undefined&quot;).</li></ol></li>
<li>Then you can call BBSeeker search function with a custom search expression parameter, e.g.:<br />
<pre>BBSeeker.findElements(&quot;.bobwai--app-header-button/div[text=DASHBOARD]&quot;);</pre></li></ol><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="c13a4059-3b15-43e2-a459-27e1af19f29f"><ac:rich-text-body>
<p><em>If you get &quot;BBSeeker is not defined&quot; error when calling the script, just rerun it (step 1) - make sure you are on Inspire Cloud pages (or any other bobril based application).</em></p></ac:rich-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="warning" ac:schema-version="1" ac:macro-id="434cf282-5997-4f62-8db2-674dcdc11d03"><ac:parameter ac:name="title">BBSeeker &quot;Spy translations&quot;</ac:parameter><ac:rich-text-body>
<p><ac:image><ri:attachment ri:filename="image2017-6-9_14-12-34.png" /></ac:image></p>
<p>If&nbsp; &quot;Spy translations&quot; option is active, some functions with numbers may not work properly. E.g. <em>bobwai--spinner</em> component does not work correctly with decimal number. To confirm the bug try to deactivate the option&nbsp;first or confirm it in another browser.&nbsp;</p></ac:rich-text-body></ac:structured-macro>
<h2>Usage in a C# test project</h2>
<p>Usage in a C# test project is very&nbsp;straightforward. BBSeeker package includes class <strong>WebDriverExtensions&nbsp;</strong>which extends Selenium&nbsp;<strong>IWebDriver&nbsp;</strong>with a few new methods. These methods serve as interfaces to inject and call BBSeeker script inside the webdriver.</p>
<p>To use the extension methods just add &quot;<strong>using BBSeeker;</strong>&quot; directive at the beginning of your test class, i.e. methods can be called like:</p>
<pre>    driver.FindElement(&quot;.bobwai--app-header-button/div[text=DASHBOARD]&quot;);</pre><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="3455fb48-18ee-4607-af59-cacacf53a8c0"><ac:parameter ac:name="language">c#</ac:parameter><ac:parameter ac:name="title">Available Methods:</ac:parameter><ac:parameter ac:name="collapse">true</ac:parameter><ac:plain-text-body><![CDATA[//The most of the methods also accept parent element as search root as the last optional parameter.
//Sets implicit default timeout to methods which are using it (e.g. FindElementsWithTimeout).
//Default timeout is 2 seconds.
SetBBSeekerDefaultTimeout(this IWebDriver driver, uint timeoutInSeconds);


//Activates/deactivates indication of which texts can be translated. After activation the texts which can be translated are trapped between "[" and "]".
void spyTranslations(this IWebDriver driver, bool enable)


//Returns a list of IWebElements matching the "bbSeekerSearchExpression".
ReadOnlyCollection<IWebElement> FindElements(this IWebDriver driver, string bbSeekerSearchExpression);


//Waits up to a default timeout for elements to be available (returns as soon as the first match is found). 
//Throws TimeoutException if timeout is reached and nothing is found.
ReadOnlyCollection<IWebElement> FindElementsWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression)


//Waits up to a default timeout for elements to be available (returns as soon as the first match is found). 
//This variant uses custom timeout. 
//Throws TimeoutException if timeout is reached and nothing is found.
ReadOnlyCollection<IWebElement> FindElementsWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, uint timeout)


//Returns a single element matching the search expression or null if nothing is found.
//Throws ApplicationException if multiple matches are present.
IWebElement FindElement(this IWebDriver driver, string bbSeekerSearchExpression)


//Returns a single element matching the search expression.
//Throws ApplicationException if multiple matches are present.
//Throws TimeoutException if default timeout is reached.
IWebElement FindElementWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression)


//Returns a single element matching the search expression.
//Throws ApplicationException if multiple matches are present.
//Throws TimeoutException if custom timeout is reached.
IWebElement FindElementWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, uint timeout)


//Waits until element is not present on a page.
//Throws TimeoutException if default timeout is reached.
void WaitUntilElementIsNotPresent(this IWebDriver driver, string bbSeekerSearchExpression)


//Waits until element is not present on a page.
//Throws TimeoutException if custom timeout is reached.
void WaitUntilElementIsNotPresent(this IWebDriver driver, string bbSeekerSearchExpression, uint timeout)


//For given attribute name returns list of it's values. Size of the attribute list does match the size of matching collection of elements. 
//If element does not contain such attribute, null is returned instead.
List<string> GetAttributeList(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName)


//For given data property name returns list of it's values. Size of the data list does match the size of matching collection of elements. 
//Will work for simple data types only.
//If element does not contain such data, null is returned instead.
List<string> GetDataList(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName)


//For given attribute name returns list of it's values. Size of the attribute list does match the size of matching collection of elements. 
//If element does not contain such attribute, null is returned instead.
//Uses default BBSeeker timeout.
List<string> GetAttributeListWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName)


//For given attribute name returns list of it's values. Size of the attribute list does match the size of matching collection of elements. 
//If element does not contain such attribute, null is returned instead.
//Uses custom timeout.
List<string> GetAttributeListWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName, uint timeout)


//For given data property name returns list of it's values. Size of the data list does match the size of matching collection of elements. 
//Will work for simple data types only.
//If element does not contain such data, null is returned instead.
//Uses default BBSeeker timeout.
List<string> GetDataListWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string dataName)


//For given data property name returns list of it's values. Size of the data list does match the size of matching collection of elements. 
//Will work for simple data types only.
//If element does not contain such data, null is returned instead.
//Uses custom timeout.
List<string> GetDataListWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string dataName, uint timeout)


//Returns a single attribute value matching the search expression and attribute name or null if nothing is found.
//Throws ApplicationException if multiple matches are present.
string GetAttribute(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName)


//Returns a single data value matching the search expression and data property name or null if nothing is found. Will work for simple data types only.
//Throws ApplicationException if multiple matches are present.
string GetData(this IWebDriver driver, string bbSeekerSearchExpression, string dataName)


//Returns a single attribute value matching the search expression and attribute name or null if nothing is found.
//Throws ApplicationException if multiple matches are present.
//Uses default BBSeeker timeout.
string GetAttributeWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName)


//Returns a single attribute value matching the search expression and attribute name or null if nothing is found.
//Throws ApplicationException if multiple matches are present.
//Uses custom timeout.
string GetAttributeWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string attributeName, uint timeout)


//Returns a single data value matching the search expression and data property name or null if nothing is found. Will work for simple data types only.
//Throws ApplicationException if multiple matches are present.
//Uses default BBSeeker timeout.
string GetDataWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string dataName)


//Returns a single data value matching the search expression and data property name or null if nothing is found. Will work for simple data types only.
//Throws ApplicationException if multiple matches are present.
//Uses custom timeout.
string GetDataWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string dataName, uint timeout)


//Finds element matching the expression, extracts value of a property in ctx and returns it.
string GetCtx(string bbSeekerSearchExpression, string ctxPropertyName)


//Finds all elements matching the expression, extracts context property value and returns it in a list.
List<string> GetCtxList(string bbSeekerSearchExpression, string ctxPropertyName)


//Finds element matching the expression, extracts value of a property in ctx and returns it.
string GetCtxWithTimeout(string bbSeekerSearchExpression, string ctxPropertyName, uint timeout)


//Finds all elements matching the expression, extracts context property value and returns it in a list.
List<string> GetCtxListWithTimeout(string bbSeekerSearchExpression, string ctxPropertyName, uint timeout)


// [since 2.3.1] experimental feature, requires compatible bobwai component, more info: Lukáš Najman
//Finds element matching the expression and attempts to extract value of ctx.fileInput property as instance of IWebElement.
IWebElement GetFileInput(string bbSeekerSearchExpression, string ctxPropertyName)


// [since 2.3.1] experimental feature, requires compatible bobwai component, more info: Lukáš Najman
//Finds all elements matching the expression, extracts cxt.fileInput property value as IWebElement and returns it in a list.
List<IWebElement> GetFileInputList(string bbSeekerSearchExpression, string ctxPropertyName)


// [since 2.3.1] experimental feature, requires compatible bobwai component, more info: Lukáš Najman
//Finds element matching the expression and attempts to extract value of ctx.fileInput property as instance of IWebElement.
IWebElement FileInputWithTimeout(string bbSeekerSearchExpression, string ctxPropertyName, uint timeout)


// [since 2.3.1] experimental feature, requires compatible bobwai component, more info: Lukáš Najman
//Finds all elements matching the expression, extracts cxt.fileInput property value as IWebElement and returns it in a list.
List<IWebElement> FileInputListWithTimeout(string bbSeekerSearchExpression, string ctxPropertyName, uint timeout)


// [since 2.4.1] Finds element matching the expression, extracts property value and returns it.
string GetProperty(this IWebDriver driver, string bbSeekerSearchExpression, string propertyPat


// [since 2.4.1] Finds element matching the expression, extracts property value and returns it.
string GetPropertyWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string propertyPath)


// [since 2.4.1] Finds all elements matching the expression, extracts property value and returns it in a list.
List<string> GetPropertyList(this IWebDriver driver, string bbSeekerSearchExpression, string propertyPath)


// [since 2.4.1] Finds all elements matching the expression, extracts property value and returns it in a list.
List<string> GetPropertyListWithTimeout(this IWebDriver driver, string bbSeekerSearchExpression, string propertyPath, uint timeout)


// [since 1.7.1] Returns position of the last click in the browser viewport.
// REQUIRES that any BBSeeker search method is executed before this so that BBSeeker is injected (only clicks after BBSeeker injection are detected).
public static Point GetLastClickPosition(this IWebDriver driver)
]]></ac:plain-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="e41d4730-5f8b-4af8-9a16-4321d67c9edf"><ac:rich-text-body>
<p><em>C# methods use minified script version by default (chrome driver had issues with raw version). If needed BBSeeker can be instructed to use raw version by setting: BBSeekerScript.UseMinified = false;</em></p></ac:rich-text-body></ac:structured-macro>
<h2>Custom root selection</h2>
<p>Ability to select custom search root was added in BBSeeker 1.6.0. All above mentioned methods now accept HTML element as custom root for search (i.e. only DOM of this element will be searched for results). Custom root can be specified as the last optional parameter of these methods.</p>
<p>This means you can for example find popup DIV in the first search and then reuse the found element as the root in the following queries to find inputs, buttons and other elements inside the said popup.</p>
<h2>Search Expressions</h2>
<p>BBSeeker search expressions consist of a several parts and can be chained to form parent =&gt; child search sequence.</p>
<h3>Tag, Bobril ID, key or a &quot;*&quot; mask</h3>
<p>Tag or Bobril ID is mandatory part of an expression on each level. For example you have to use &quot;input&quot; tag if you want input elements on a page or &quot;.<span style="color: rgb(34,34,34);">bobwai--app-header-button</span>&quot; if you want elements with Bobril ID &quot;<span style="color: rgb(34,34,34);">bobwai--app-header-button</span>&quot;.</p>
<p>Since version 1.7.0 there is also possibility to search by Bobril &quot;key&quot; property using '#' character in the expression syntax.</p>
<ul>
<li>You can also use &quot;*&quot; character as a mask. Mask will match any tag so it can be useful in some scenarios (e.g. any tag matching some filter inside a parent element).&nbsp;</li>
<li>Tag and ID can be combined on the same level if needed, see next section.</li></ul>
<p><ac:image ac:border="true" ac:width="350"><ri:attachment ri:filename="image2017-8-29_8-24-51.png" /></ac:image></p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="6f09faf4-7ec7-4ef2-a055-6fb7f67c7ba3"><ac:rich-text-body>
<p><em>Mask can't be used for Bobril ID so div.* will not work.</em></p></ac:rich-text-body></ac:structured-macro>
<h3><span style="color: rgb(0,0,0);">Bobril ID prefix &quot;.&quot;</span></h3>
<p><span style="color: rgb(34,34,34);">Character &quot;.&quot; is a&nbsp;</span><strong>mandatory prefix</strong><span style="color: rgb(34,34,34);">&nbsp;for Bobril ID <span style="color: rgb(34,34,34);">(since 1.3.0)&nbsp;</span>and also serves as a separator between HTML tag and Bobril ID, e.g.:</span></p>
<p><span style="color: rgb(34,34,34);"><span style="color: rgb(255,0,0);"><strong>div.bobwai--app-header-button&nbsp;</strong></span>=</span><span style="color: rgb(34,34,34);">&nbsp;any &quot;div</span><span style="color: rgb(34,34,34);">&quot; tag with Bobril ID &quot;</span><span style="color: rgb(34,34,34);">bobwai--app-header-button</span><span style="color: rgb(34,34,34);">&quot;.</span></p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="a26746c6-d464-4dbd-afc7-70e05065194e"><ac:rich-text-body>
<p><em><span style="color: rgb(34,34,34);">Tag is in this case optional and can be usually ommited so simply &quot;.</span><span style="color: rgb(34,34,34);">bobwai--app-header-button</span><span style="color: rgb(34,34,34);">&quot; would return the same result.</span></em></p></ac:rich-text-body></ac:structured-macro>
<h3><span style="color: rgb(0,0,0);">Bobril key prefix &quot;#&quot;</span></h3>
<p>Character &quot;#&quot; is a mandatory prefix for Bobril &quot;key&quot; property matching (since 1.7.0)<span style="color: rgb(34,34,34);"><span style="color: rgb(34,34,34);">&nbsp;</span>and also serves as a separator between HTML tag and Bobril &quot;key&quot;, e.g.:</span></p>
<p><span style="color: rgb(34,34,34);"><span style="color: rgb(34,34,34);"><span style="color: rgb(255,0,0);"><strong>div#your-key&nbsp;</strong></span>=</span><span style="color: rgb(34,34,34);">&nbsp;any &quot;div</span><span style="color: rgb(34,34,34);">&quot; tag with Bobril &quot;key&quot; property value &quot;your-key</span><span style="color: rgb(34,34,34);">&quot;.</span></span></p>
<p><span style="color: rgb(34,34,34);">Search by key also supports substring search using mask character &quot;*&quot; which is equivalent to 0-N characters, e.g.:</span></p>
<p><span style="color: rgb(34,34,34);"><span style="color: rgb(34,34,34);"><span style="color: rgb(255,0,0);"><strong>#*aaa*bbb*ccc&nbsp;</strong></span>=</span><span style="color: rgb(34,34,34);">&nbsp;any element</span><span style="color: rgb(34,34,34);">&nbsp;with Bobril &quot;key&quot; containing &quot;aaa&quot; substring followed by &quot;bbb&quot; and which is ending with &quot;ccc&quot;, so for example &quot;my<strong>aaa</strong>key<strong>bbb</strong>search<strong>ccc</strong>&quot; will match.</span></span></p>
<h3>Level separator &quot;/&quot;</h3>
<p>Character &quot;/&quot; serves as a level separator between parent and child element, e.g.:</p>
<p><span style="color: rgb(255,0,0);"><strong>.bobwai--table/tbody</strong></span>&nbsp;= means &quot;tbody&quot; element inside element with Bobril ID&nbsp;&quot;bobwai--table&quot;.</p>
<h3>Indirect Child &quot;~&quot;</h3>
<p>Character &quot;~&quot; means that searched child does not have to be a direct child, i.e. searched element is somewhere inside a tree where parent is a root element, e.g.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field/~input</span> </strong>= means input &quot;somewhere&quot; inside parent element with Bobril ID &quot;bobwai--l-field&quot;.</p>
<h3>Parent &quot;^&quot;</h3>
<p>Character &quot;^&quot; selects a parent of an element. It has to be used alone instead of a tag/Bobril ID and does not support any filtering, e.g.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field/^/^</span>&nbsp;</strong>= means parent of a parent of the element with Bobril ID &quot;bobwai--l-field&quot;.</p>
<p>Since 2.4.2 there is also an option to combine parent selector with a standard selector. This results in BBSeeker attempting to find the nearest parent that match the specified standard selector, e.g.:<br /><strong><span style="color: rgb(255,0,0);">.bobwai--label[$content=Companies]/^.bobwai--l-field/~.bobwai&ndash;combobox</span></strong>&nbsp;= should find label with &quot;Companies&quot; content, then select the nearest parent bobwai--l-field parent, and from there select a nested child combobox.<br /><br /><ac:image ac:width="350"><ri:attachment ri:filename="image2018-12-12_9-12-42.png" /></ac:image></p><ac:structured-macro ac:name="warning" ac:schema-version="1" ac:macro-id="5468aed0-11a6-46e6-aa53-3f5bf0f060e3"><ac:parameter ac:name="title">2.4.2 - new feature warning</ac:parameter><ac:rich-text-body>
<p>Parent selector combined with standard selector to find the nearest matching parent should work in most of the cases since it is internally using the same code to match the parent as the rest of the BBSeeker.</p>
<p>But the feature was not extensively tested since the amount of possible combinations is too large. Please report any bugs or unexpected behaviour to Hynek Hladik (I will try to either fix the issue or add it as a limitation here).</p></ac:rich-text-body></ac:structured-macro>
<p><br /></p>
<h3>Sibling &quot;&gt;&gt;&quot;, &quot;&gt;offset&gt;&quot;, &quot;&lt;&lt;&quot;, &quot;&lt;offset&lt;&quot;</h3>
<p>Allows to select sibling selection.</p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="00c2d7d3-6168-4676-891d-8706b82a595a"><ac:parameter ac:name="title">Supported since 1.6.1</ac:parameter><ac:rich-text-body>
<p>This functionality was added in BBSeeker version 1.6.1</p></ac:rich-text-body></ac:structured-macro>
<h5><span style="color: rgb(128,128,128);">Next sibling</span></h5>
<p>Selector &quot;&gt;&gt;&quot; allows selection of the next sibling of the current element, e.g.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field/&gt;&gt;</span>&nbsp;</strong>= sibling directly following the element with Bobril ID &quot;bobwai--l-field&quot;.</p>
<p>You can also specify custom offset counted from the position of the current element, i.e. 0 is current element, 1 is the first sibling, 2 is the second sibling, etc.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field/&gt;3&gt;</span>&nbsp;</strong>= means the third sibling of the element with Bobril ID &quot;bobwai--l-field&quot;.</p>
<h5>Previous sibling</h5>
<p>Selector &quot;&lt;&lt;&quot; allows selection of the previous sibling of the current element, e.g.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field/&lt;&lt;</span>&nbsp;</strong>= sibling directly preceding the element with Bobril ID &quot;bobwai--l-field&quot;.</p>
<p>You can also specify custom offset counted from the position of the current element, i.e. 0 is current element, 1 is the previous sibling, 2 is a sibling preceding the previous sibling, etc.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field/&lt;2&lt;</span>&nbsp;</strong>= means the second sibling before the element&nbsp;with Bobril ID&nbsp;&quot;bobwai--l-field&quot;.</p><ac:structured-macro ac:name="warning" ac:schema-version="1" ac:macro-id="ef91eac4-52e8-45df-b2c2-81f89366f12f"><ac:parameter ac:name="title">Custom offset</ac:parameter><ac:rich-text-body>
<p>Custom offset does support only positive integers. Zero, negative numbers, non-integers, etc. will result either in empty results or errors.</p></ac:rich-text-body></ac:structured-macro>
<h3><span style="color: rgb(111,111,110);">Filters &quot;[...]&quot;</span></h3>
<p>Filters can be added directly behind tag (if Bobril ID is not used) or behind Bobril ID as a pair of square brackets &quot;[...]&quot; where &quot;...&quot; are one of the filter types. Filter is applied on a level where it is declared, e.g.</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--l-field[0]/~input </span></strong>= means &quot;input&quot; elements inside <u>the first</u> &quot;bobwai--l-field&quot;.</p>
<h5>Index Filter - single item</h5>
<p>Simply a number in a square brackets, e.g <span style="color: rgb(255,0,0);"><strong>div[2]</strong></span>. It is applied after all matches from the current level are returned, i.e. array is trimmed to a single value specified by an index.</p>
<p>You can also select the last element by using &quot;<span style="color: rgb(255,0,0);">last()</span>&quot; instead of an index, e.g. <span style="color: rgb(255,0,0);"><strong>div[last()] </strong></span>if you want last div, or<strong><span style="color: rgb(255,0,0);"> div[last()-1]</span> </strong>if you want second div from the end.</p>
<h5>Child Index Filter - multiple items</h5>
<p>Number prefixed by &quot;:&quot; in a square brackets, e.g <span style="color: rgb(255,0,0);"><strong>tr/td[:2]</strong></span>&nbsp;will return every 3rd cell from each row on the page.</p>
<p>Unlike &quot;Index Filter&quot;, child index filter can be combined with other filters on the same search expression level. <br />When combining child index filter with other filters, it is very IMPORTANT to <span style="color: rgb(0,0,0);">keep</span> in mind that context of the filter is related to resultset of the used filters, e.g.:</p>
<p><span style="color: rgb(255,0,0);"><strong>table/~td[@textContent~Text]and[:0]</strong></span>&nbsp;will return the first cell with text &quot;Text&quot; from each table.</p>
<p>You can also use &quot;<span style="color: rgb(255,0,0);">last()</span>&quot; keyword and It's &quot;<span style="color: rgb(255,0,0);">last()-x</span>&quot; variant where &quot;<span style="color: rgb(255,0,0);">x</span>&quot; is offset from the last element, e.g.:</p>
<p><span style="color: rgb(255,0,0);"><strong>table/<span style="color: rgb(255,0,0);"><strong>~</strong></span>tr/td[:last()]&nbsp;</strong><span style="color: rgb(0,0,0);">will return the last cell from each row from of any table,</span></span></p>
<p><span style="color: rgb(255,0,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(255,0,0);"><strong>table/<span style="color: rgb(255,0,0);"><strong>~</strong></span>tr/td[:last()-2]&nbsp;</strong><span style="color: rgb(0,0,0);">will return the 3rd cell from the end from each row of any table.</span></span></span></span></p>
<h5><span>Filter comparison options and limitations<br /></span></h5>
<p><span>String comparison - can be used for text children, element attributes and bobril data (see sections ):</span></p>
<ul>
<li><span>&quot;=&quot; is strict (i.e. exact) match operator, e.g. <strong><span style="color: rgb(255,0,0);">div<span><strong><span style="color: rgb(255,0,0);">[</span></strong></span>text=DASHBOARD]</span></strong> will match any div with a text child &quot;DASHBOARD&quot;.<br /></span></li>
<li><span>&quot;~&quot; is non-strict (i.e. contains) operator, <span>e.g. <strong><span style="color: rgb(255,0,0);"><span style="color: rgb(255,0,0);">div<span style="color: rgb(255,0,0);">[</span></span></span><span style="color: rgb(255,0,0);">text~DASHBOARD]</span></strong> will match any div with a text child <u>having substring</u> &quot;DASHBOARD&quot;</span>.<br /></span></li>
<li><span>&quot;*=&quot; is &quot;starts with&quot; operator, e.g. <span><span><strong><span style="color: rgb(255,0,0);"><span style="color: rgb(255,0,0);">div<span style="color: rgb(255,0,0);">[</span></span></span><span style="color: rgb(255,0,0);">text*=DASHBOARD]</span></strong> will match any div with a text child <u>starting with substring</u> &quot;DASHBOARD&quot;</span></span>.<br /></span></li>
<li><span>&quot;^=&quot; <span>is &quot;ends with&quot; operator, e.g. <span><span><strong><span style="color: rgb(255,0,0);"><span style="color: rgb(255,0,0);">div<span style="color: rgb(255,0,0);">[</span></span></span><span style="color: rgb(255,0,0);">text^=DASHBOARD]</span></strong> will match any div with a text child <u>ending with substring</u> &quot;DASHBOARD&quot;.</span></span></span></span></li></ul>
<p><span>String comparison limitations:</span></p>
<ul>
<li><span>String comparison is <u>case-sensitive only</u>.</span></li></ul>
<h5>Text Filter</h5>
<p>Filter starting with string &quot;text=&quot; immediately followed by matched text is a <strong>strict variant&nbsp;</strong>requiring exact match, e.g.:</p>
<p><strong><span style="color: rgb(255,0,0);">.bobwai--app-header/~div[text=DASHBOARD]</span> </strong>= any &quot;div&quot; with text &quot;DASHBOARD&quot; somewhere inside &quot;bobwai--app-header&quot;.</p>
<p>Filter starting with string &quot;text~&quot; immediately followed by matched text is a&nbsp;<strong>contains variant</strong> which matches substring, e.g.:</p>
<p><strong><span><span style="color: rgb(255,0,0);">div[text~USER]</span><span><span style="color: rgb(255,0,0);">&nbsp;</span></span></span></strong>= any &quot;div&quot; whose text contains substring &quot;USER&quot;.</p>
<h5><span style="color: rgb(172,172,171);">Attribute Filter</span></h5>
<p>Filter starting with &quot;@&quot; character followed by an attribute name &quot;=&quot; character and attribute value, e.g.:</p>
<p><span style="color: rgb(255,0,0);"><strong>input[@placeholder=Current Password]</strong> </span>= any input with &quot;placeholder&quot;&nbsp;attribute and atribute value &quot;Current Password&quot;.</p>
<h5><span>Data Filter</span></h5>
<p>Filter starting with &quot;$&quot; character followed by a data variable name &quot;=&quot; character and variable value, e.g.:</p>
<p><span style="color: rgb(255,0,0);"><strong>.bobwai--sidebar-item-collapsible[$isExpanded=true]&nbsp;</strong></span>= any component with Bobril ID &quot;<span style="color: rgb(34,34,34);">.bobwai--sidebar-item-collapsible</span>&quot; and data variable named &quot;isExpanded&quot;&nbsp;with value &quot;true&quot; (sample below).</p>
<p><br /></p>
<p><ac:image ac:height="400"><ri:attachment ri:filename="image2016-9-29 16:20:24.png" /></ac:image></p>
<h5>Filter Joining &quot;and&quot;</h5>
<p>Since BBSeeker 1.3.5 you can join two or more filters using &quot;and&quot;, e.g.</p>
<p><span style="color: rgb(255,0,0);"><strong>div[text~Hello]and[text~World!]</strong></span> = any divs which contain text with substrings &quot;Hello&quot; and &quot;World&quot;.</p><ac:structured-macro ac:name="warning" ac:schema-version="1" ac:macro-id="ccd3e28a-e3f6-41a2-82ad-a8649b18556a"><ac:parameter ac:name="title">Filter combination with Index filter is not supported</ac:parameter><ac:rich-text-body>
<p>Most of the filters can be combined, exception is an index filter which is unsupported at this time.</p></ac:rich-text-body></ac:structured-macro>
