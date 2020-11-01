# How to use the HL7 Enumerator for Decoding HL7 Messages
  -------------------------------------------------------

## Test Data
For the following examples, lets assume we have teh following test data defined

```
var msgText = @"MSH|^~\&|CERNER||PriorityHealth||||ORU^R01|Q479004375T431430612|P|2.3|" + "\r" +
  @"PID|||001677980~212323112^^^AUTH^MR^TESTING||SMITH^CURTIS||19680219|M||||||||||929645156318|123456789|" + "\r" +
  @"PD1||||1234567890^LAST^FIRST^M^^^^^NPI|" + "\r" +
  @"OBR|1|341856649^HNAM_ORDERID|000002006326002362|648088^Basic Metabolic Panel|||20061122151600|||||||||1620^Hooker^Robert^L||||||20061122154733|||F|||||||||||20061122140000|" + "\r" +
  @"OBX|1|NM|GLU^Glucose Lvl||59|mg/dL|65-99^65^99|L|||F|||20061122154733|" + "\r" +
  @"OBX|2|NM|ALT^Alanine Aminotransferase||23|umol/L|2-20^65^1000|H|||F|||20061122154733|" + "\r" +
  @"OBX|3|NM|8893-0^Pulse rate^LN^78564009^^SCT|1.9.2.1|70|bpm^^ISO+||N|||F|||201706071449+1000" + "\r";
```

## Parse Only
Used when you don't want to proces the whole message, just check fields.  For example,
 + Determine if the message type is supported by the application
 + For logging purposes where the system is simply storing the whole message

```
  // Dont want to process the whole message? Use the Parse Only Method to check fields before processing
  Console.WriteLine("\r\nProcessing ORU Message " + HL7Message.ParseOnly(msgText, "MSH.10"));
```
Produces:
```
Processing ORU Message Q479004375T431430612
```

## Creating a HL7Message Object

There are 3 methods for creating a HL7Message object instantce from Text;

### Method 1 : Implicit cast

```
  HL7Message mesgImplicit = msgText;
```
### Method 2 : Explicit cast
```
  var mesgExplicit = (HL7Message)msgText;
```

### Method 3 : Use the Constructor;
```
  var mesgFromCtor = new HL7Message(msgText);
```

**_All Three methods produce the same result._**

```
  Console.WriteLine($"TypeOf mesgImplicit {mesgImplicit.GetType()} - {mesgImplicit.Element("MSH")}");
  Console.WriteLine($"TypeOf mesgExplicit {mesgExplicit.GetType()} - {mesgExplicit.Element("MSH")}");
  Console.WriteLine($"TypeOf mesgfromCtor {mesgFromCtor.GetType()} - {mesgFromCtor.Element("MSH")}");
```

Output:

```
  TypeOf mesgImplicit HL7Enumerator.HL7Message - MSH|^~\&|CERNER||PriorityHealth||||ORU^R01|Q479004375T431430612|P|2.3|
  TypeOf mesgExplicit HL7Enumerator.HL7Message - MSH|^~\&|CERNER||PriorityHealth||||ORU^R01|Q479004375T431430612|P|2.3|
  TypeOf mesgfromCtor HL7Enumerator.HL7Message - MSH|^~\&|CERNER||PriorityHealth||||ORU^R01|Q479004375T431430612|P|2.3|
```


## Extracting Segments, Fields and Subfields.

The Property `HL7Message.Element` allows you to access any part of a HL7 Message from a Segment to 
a sub-field using a simple Text Descriptor.

### Extract a Single field

```
  // Use the Element property to extract ANY specific field/subfield OR Group of fields/subFields
  Console.WriteLine($"Message received from Sending system {mesg.Element("MSH.3")}");
```

### Extract a Whole Segment
```
  Console.Write("A whole PD1 Segment :\r\n  ");
  Console.WriteLine(mesg.Element("PD1"));
```

### Extract a Repeating Field 
```
  Console.WriteLine("\A SET of repeating Fields: eg PID.3[]");
  var c = 0;
  mesg.Element("PID.3[]").ForEach(id => Console.WriteLine($"Repitition {++c}: {id}"));
```

Output:
```
Message received from Sending system CERNER

A whole PD1 Segment :
  PD1||||1234567890^LAST^FIRST^M^^^^^NPI|

A SET of repeating Fields: eg PID.3[]
Repitition 1: 001677980
Repitition 2: 212323112^^^AUTH^MR^TESTING
```


## Using LINQ with HL7Messages.

Use the `HL7Message.ALLSegments` property with LINQ to extract and manipulate any part/subpart of a message

### Using Primitive (Low Level) Elements

```
  Console.WriteLine("Test Names: ");
  var OBXTestNames = mesg.AllSegments("OBX").Select(o => o.Element("*.3.2"));
  // Note the use of the "*" wildcard - avoids needing to specify the Segment level.
```
Implicit string casting allows you to treat any **Element** as a string

```
  Console.WriteLine($"The message contains {OBXTestNames.Count()} Test Results:");
  foreach (string testName in OBXTestNames) Console.WriteLine($"  {testName}");
```

```
The message contains 3 Test Results:
  Glucose Lvl
  Alanine Aminotransferase
  Pulse rate
```


### Use LINQ on ANY Element at any level to iterate over sub-elements

```
  var NonEmptyComponentsInPD1 =
      mesg.Element("PD1.4").Where(f => !string.IsNullOrWhiteSpace(f));
  Console.WriteLine($"PID.3 has {(mesg.Element("PD1.4").Count)} components, and {NonEmptyComponentsInPD1.Count()} have data");
  foreach (var component in NonEmptyComponentsInPD1) Console.WriteLine($"  {component}");
```

Output:
```
PID.3 has 9 components, and 5 have data
  1234567890
  LAST
  FIRST
  M
  NPI

```

## Use Self Defined Constants for Cleaner Code.

```
  const string PatientFamilyName = "PID.5.1";
  const string PatientGivenName = "PID.5.2";

  // now use the constants in your code.
  Console.WriteLine($"Patients Name is : {mesg.Element(PatientFamilyName)}, {mesg.Element(PatientGivenName)}.");
```

```
Patients Name is : SMITH, CURTIS.
```


## Use the "HL7Types" Namespace Helpers to get safely get Numbered Field Values from components

The `HL7Element` class is an _**IEnumerable class of itself**_.  This means that there **may** be a 
populated `HL7Elements.Value` property OR the values may be contained in nested List<HL7Elements>.

The Helper methods _**ElementValue**_ and _**IndexedElement**_ provide **safe** access to list Elements
without the need for null checking.

It is important to remember that `HL7Element` Lists are Zero Based.  String accesors are 1 based.
In the case of _**SEGMENT FIELDS are ZERO based but in Segments the Segment Name is Element 0, so 
the FIELD Numbers still correspond to the HL7 field numbers.  

```
    // Segment fields (correspond to field Ids)
    const int fldSequence = 1;
    const int fldDataType = 2;
    const int fldTestName = 3;
    const int fldValue = 5;
    const int fldUnits = 6;
    const int fldRefRange = 7;
    const int fldAbFlag = 8;

    // BUT Components are numbered 0 to n (not 1 to n).
    const int cvTestName = 1;
    const int cvTestCode = 0;
```

Now use our defintions to extract using Data Type primitives ElementValue and IndexedElement

```
    Console.WriteLine("Use Safe Element Options to Output only the Numeric test Results:\r\n");
    mesg.AllSegments("OBX") // Test Segments
        .Where(o => o.ElementValue(fldDataType).Equals("NM")) // numeric fields
        .Select(o => $"{o.ElementValue(fldSequence),2}. " +
         $"{o.IndexedElement(fldTestName).ElementValue(cvTestName),-30} " + // test name
         $"({o.IndexedElement(fldTestName).ElementValue(cvTestCode),-6}) " +  // test code
         $"{o.IndexedElement(fldValue),6} " +     // test value
         $"{o.IndexedElement(fldUnits).ElementValue(0),-6} " + // units
         $"({o.IndexedElement(fldRefRange).ElementValue(0),-6}) " + // Range first field
         $"{(o.ElementValue(fldAbFlag).Equals("N") ? "" : o.ElementValue(fldAbFlag))}" // Abflag 
   ).ToList()
        .ForEach(testResult => Console.WriteLine($"  {testResult}"));
```

```
Use Safe Element Options to Output only the Numeric test Results:

   1. Glucose Lvl                    (GLU   )     59 mg/dL  (65-99 ) L
   2. Alanine Aminotransferase       (ALT   )     23 umol/L (2-20  ) H
   3. Pulse rate                     (8893-0)     70 bpm    (      )
```

