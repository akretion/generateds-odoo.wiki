The XSD inclusion pattern is typically:

```
UBL-Invoice-2.2.xsd                          We want it! possivly every doc of maindoc in its own file
    CommonAggregateComponents-2              We want it, possibly in a single file.
    CommonBasicComponents-2                  We want to simplify them to XSD basic types
    CommonExtensionComponents-2              We want to simplify them to XSD basic types
```

```
rvalyi@rvalyi-laptop:~/Downloads/UBL-2.2/xsd/common$ grep -r base UBL-CommonBasicComponents-2.2.xsd | sort | uniq
         <xsd:restriction base="qdt:AllowanceChargeReasonCodeType"/>
         <xsd:restriction base="qdt:ChannelCodeType"/>
         <xsd:restriction base="qdt:ChipCodeType"/>
         <xsd:restriction base="qdt:CountryIdentificationCodeType"/>
         <xsd:restriction base="qdt:CurrencyCodeType"/>
         <xsd:restriction base="qdt:DocumentStatusCodeType"/>
         <xsd:restriction base="qdt:LanguageCodeType"/>
         <xsd:restriction base="qdt:LatitudeDirectionCodeType"/>
         <xsd:restriction base="qdt:LineStatusCodeType"/>
         <xsd:restriction base="qdt:LongitudeDirectionCodeType"/>
         <xsd:restriction base="qdt:OperatorCodeType"/>
         <xsd:restriction base="qdt:PackagingTypeCodeType"/>
         <xsd:restriction base="qdt:PaymentMeansCodeType"/>
         <xsd:restriction base="qdt:ReceiptAdviceTypeCodeType"/>
         <xsd:restriction base="qdt:SubstitutionStatusCodeType"/>
         <xsd:restriction base="qdt:TransportEquipmentTypeCodeType"/>
         <xsd:restriction base="qdt:TransportModeCodeType"/>
         <xsd:restriction base="qdt:UnitOfMeasureCodeType"/>
         <xsd:restriction base="qdt:WeekDayCodeType"/>
         <xsd:restriction base="qdt:WeighingMethodCodeType"/>
         <xsd:restriction base="udt:AmountType"/>
         <xsd:restriction base="udt:BinaryObjectType"/>
         <xsd:restriction base="udt:CodeType"/>
         <xsd:restriction base="udt:DateType"/>
         <xsd:restriction base="udt:IdentifierType"/>
         <xsd:restriction base="udt:IndicatorType"/>
         <xsd:restriction base="udt:MeasureType"/>
         <xsd:restriction base="udt:NameType"/>
         <xsd:restriction base="udt:NumericType"/>
         <xsd:restriction base="udt:PercentType"/>
         <xsd:restriction base="udt:QuantityType"/>
         <xsd:restriction base="udt:RateType"/>
         <xsd:restriction base="udt:TextType"/>
         <xsd:restriction base="udt:TimeType"/>
```


```python
import sys
import os
from lxml import etree as etree_

mappings = [(('TextType', 'CodeType', 'NameType','IdentifierType'), 'xs:string'),
    (('QuantityType', 'NumericType', 'MeasureType', 'PercentType'), 'xs:float'),
    (('AmountType',), 'xs:decimal'),
    (('DateType',), 'xs:date'),
    (('TimeType',), 'xs:time'),
    ]

def fix_commonBasicComponents(infile, parser=None, keep_signature=False, **kwargs):
    "accepts both NFe and nfeProc documents"
    if parser is None:
        parser = etree_.ETCompatXMLParser()
    doc = etree_.parse(infile, parser=parser, **kwargs)
    root = doc.getroot()
    cpx_types = {}
    for child in root:
        if child.tag == "{http://www.w3.org/2001/XMLSchema}complexType":
          name = child.attrib.get('name')
          restriction = child[0][0]
          base = restriction.attrib.get('base')
          for kind in mappings:
              for item in kind[0]:
                  if item in base:
                      cpx_types[name] = kind[1]
    print("MMM", cpx_types)
    for child in root:
        if child.tag == "{http://www.w3.org/2001/XMLSchema}element":
            child_type = child.attrib.get('type')
            if cpx_types.get(child_type):
                #print(child.attrib.get('name'), cpx_types.get(child_type))
                child.set('type', cpx_types.get(child_type))
    subtree = etree_.ElementTree(root)
    subtree.write(infile, encoding='utf-8')

fix_commonBasicComponents('/home/rvalyi/Downloads/UBL-2.2/xsd/common/UBL-CommonBasicComponents-2.2.xsd')
```