#### 1. Converting raw XML into Nokogiri document

```
xml_doc = Nokogiri::XML(raw_xml)
```

#### 2. Splitting the Nokogiri document into nodes

```
xml_doc.xpath("PhysicalProperty/Property") # using xpath
xml_doc.css("PhysicalProperty Property")   # using css
```

#### 3. Converting a nokogiri node to a string then to a Ruby hash

[Hash.from_xml](http://apidock.com/rails/v4.2.1/Hash/from_xml/class)

```
hash = Hash.from_xml(xml_node.to_s)
```
