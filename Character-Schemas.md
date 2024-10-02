This page defines the schemas used in the _character-data.json_ file.

# Character Schema
<table border=1>
    <tr>
		<th>Property Name</th>
		<th>Type</th>
		<th>Required</th>
		<th>Acceptable Values</th>
    </tr>
	<tr>
		<td>name</td>
		<td><code>string</code></td>
		<td>true</td>
		<td>Any string</td>
	</tr>
	<tr>
		<td>imageFile</td>
		<td><code>string</code></td>
		<td>false</td>
		<td>Filename of an image from <i>assets/images/</i></td>
	</tr>
	<tr>
		<td>physicalTraits</td>
		<td><code>object</code></td>
		<td>true</td>
		<td>PhysicalTraits object</td>
	</tr>
	<tr>
		<td>skillSet</td>
		<td><code>object</code></td>
		<td>true</td>
		<td>SkillSet object</td>
	</tr>
	<tr>
		<td>haki</td>
		<td><code>object</code></td>
		<td>false</td>
		<td>Haki object</td>
	</tr>
	<tr>
		<td>devilFruit</td>
		<td><code>object</code></td>
		<td>false</td>
		<td>DevilFruit object</td>
	</tr>
</table>

## Sub-Schemas
### physicalTraits Schema
<table border=1>
    <tr>
		<th>Property Name</th>
		<th>Type</th>
		<th>Required</th>
		<th>Acceptable Values</th>
    </tr>
	<tr>
		<td>durability</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>race</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>strength</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
</table>

### skillSet Schema
<table border=1>
    <tr>
		<th>Property Name</th>
		<th>Type</th>
		<th>Required</th>
		<th>Acceptable Values</th>
    </tr>
	<tr>
		<td>captain</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>combat</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>cooking</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>medicine</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>mind</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>music</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>navigation</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>sensei</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>ships</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>sniping</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>swords</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
</table>

### haki Schema
<table border=1>
    <tr>
		<th>Property Name</th>
		<th>Type</th>
		<th>Required</th>
		<th>Acceptable Values</th>
    </tr>
	<tr>
		<td>armament</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>observation</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>conqueror</td>
		<td><code>number</code></td>
		<td>false</td>
		<td>Range: 0-9</td>
	</tr>
</table>

### devilFruit Schema
<table border=1>
    <tr>
		<th>Property Name</th>
		<th>Type</th>
		<th>Required</th>
		<th>Acceptable Values</th>
    </tr>
	<tr>
		<td>mastery</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
	<tr>
		<td>power</td>
		<td><code>number</code></td>
		<td>true</td>
		<td>Range: 0-9</td>
	</tr>
</table>