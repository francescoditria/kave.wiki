`import java.util.ArrayList;`<br>
`import core.Engine;`<br>
`...`<br>
`...`<br>
`Engine db=new Engine("example");`<br>
`db.put("A1", "firstname", "George", "Person");`<br>
`db.put("A1", "lastname", "Lucas", "Person");`<br>
`db.put("A1", "telephone", "11111", "Person");`<br>
`db.put("A1", "telephone", "2222", "Person");`<br>
`ArrayList al=db.get("A1", "firstname", "Person");`<br>
`int n=al.size();`<br>
`int i;`<br>
`for(i=0;i<n;i++)`<br>
`{`<br>
	`System.out.println(al.get(i));`<br>
`}`<br>
`db.save();`