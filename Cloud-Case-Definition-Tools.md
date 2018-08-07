# General Configuration Structure
1)	${CLOUDTEST_HOME}/cloudtest<br>
Config:  Defined general config files, such as PluginConfig.xml<br>
TestCase: Stores all test cases in xml managed in folder structure.<br>
TestData: Stores all test data in xml. <br>
# ParameterType
0: primitive data type<br>
It can be java statement or Xstream preconize xml pay-load, e.g, 
"abc" stands for java.lang.String; 
1L stands for java.lang.Long or long
<string>abc</string> equals to "abc".<br>
1: load the test data from external xml file. The xml can be digested by Xstream engine. E.g  TestData/myTestData.xml
# For example:
 <p>
      &lt;testCase&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&lt;className&gt;com.unibeta.test.MyTest&lt;/className&gt;
    </p>
    <p>
      &#160;&#160;&#160;&lt;methodName&gt;test&lt;/methodName&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&lt;parameter&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&#160;&#160;&#160;&lt;dataType&gt;java.lang.String&lt;/dataType&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&#160;&#160;&#160;&lt;name&gt;param name&lt;/name&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&#160;&#160;&#160;&lt;parameterType&gt;0&lt;/parameterType&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&#160;&#160;&#160;&lt;value&gt;&quot;this is a string value.&quot;&lt;/value&gt;
    </p>
    <p>
      &#160;&#160;&#160;&#160;&lt;/parameter&gt;
    </p>
    <p>
      &lt;/testCase&gt;
    </p>

