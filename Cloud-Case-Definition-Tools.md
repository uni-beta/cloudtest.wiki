# General Configuration Structure
1)	${CLOUDTEST_HOME}/cloudtest
	Config:  Defined general config files, such as PluginConfig.xml
	TestCase: Stores all test cases in xml managed in folder structure.
	TestData: Stores all test data in xml. 
# ParameterType
	0: primitive data type
	It can be java statement or Xstream preconize xml pay-load, e.g, 
	"abc" stands for java.lang.String; 
	1L stands for java.lang.Long or long
	<string>abc</string> equals to "abc"
	1: load the test data from external xml file. The xml can be digested by Xstream engine. E.g  TestData/myTestData.xml
# For example:
<testCase>
    <className>com.unibeta.test.MyTest</className>
   <methodName>test</methodName>
    <parameter>
       <dataType>java.lang.String</dataType>
       <name>param name</name>
       <parameterType>0</parameterType>
       <value>"this is a string value."</value>
    </parameter>
</testCase>
