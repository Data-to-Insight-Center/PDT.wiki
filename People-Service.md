<body class="home">

  <div class="container">
    <div id="main" class="column first last span-20">
      <h1>PeopleServices</h1>
      <h1>/people</h1>
      <p class="note">Mount Point: <a href="../people">/people</a></p>
      <a name="POSTpath__people.html"></a>
      <h2>POST</h2>
      <p>
            Register a new Person
          </p>
      <h3>Request Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
            <td>personString</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>{ "provider": &lt;provider&gt;, "identifier", &lt;id&gt; }</p>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>200: {response: "success", id : &lt;ID&gt;} <br>
400 Bad Request: {response: "failure", reason : &lt;string&gt;} <br>
409 Conflict: {response: "failure", reason : &lt;string&gt;} <br>
500 Failure {response: "failure", reason : &lt;string&gt;}</p>
      <a name="GETpath__people.html"></a>
      <h2>GET</h2>
      <p>
            Return the list of people
          </p>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>[ "@context" : {},<br>
&ensp;{"@id":&lt;person_id&gt;, "email":&lt;email&gt;, "givenName" : &lt;given_name&gt;, ... },<br>
&ensp;... <br>
]</p>
        <a name="path__people_-id-.html"></a>
      <h1>/people/{id}</h1>
      <p class="note">Mount Point: <a href="../people/{id}">/people/{id}</a></p>
      <p>
        The following operations are supported on this resource:
      </p>
      <ul>
        <li><a href="#GETpath__people_-id-.html">GET</a></li>
        <li><a href="#PUTpath__people_-id-.html">PUT</a></li>
        <li><a href="#DELETEpath__people_-id-.html">DELETE</a></li>
      </ul>
      <a name="GETpath__people_-id-.html"></a>
      <h2>GET</h2>
      <p>
            Return the profile for a given person
          </p>
      <h3>Parameters</h3>
      <table>
        <tr>
          <th>name</th>
          <th>description</th>
          <th>type</th>
          <th>default</th>
        </tr>
        <tr>
          <td>id</td>
          <td>
            the assigned person ID
          </td>
          <td>path</td>
          <td></td>
        </tr>
      </table>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>200: {"@context" : {}, "@id":&lt;person_id&gt;, "email":&lt;email&gt;, "givenName" : &lt;given_name&gt;, ... } <br>
404 Not Found: {response: "failure", reason : &lt;string&gt;} <br>
409 Conflict: {response: "failure", reason : &lt;string&gt;}</p>
      <a name="PUTpath__people_-id-.html"></a>
      <h2>PUT</h2>
      <p>
            Request to update the profile for a given person
          </p>
      <h3>Parameters</h3>
      <table>
        <tr>
          <th>name</th>
          <th>description</th>
          <th>type</th>
          <th>default</th>
        </tr>
        <tr>
          <td>id</td>
          <td>
            the assigned person ID
          </td>
          <td>path</td>
          <td></td>
        </tr>
      </table>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>*/*<br/>application/xml<br/>application/json</td>
        </tr>
      </table>
      <p>200 OK: {response: &lt;string&gt;} <br>
404 Not Found: {response: "failure", reason : &lt;string&gt;} <br>
409 Conflict: {response: "failure", reason : &lt;string&gt;} <br>
500 Failure {response: "failure", reason : &lt;string&gt;}</p>
      <a name="DELETEpath__people_-id-.html"></a>
      <h2>DELETE</h2>
      <p>
            Unregister a person and remove their profile
          </p>
      <h3>Parameters</h3>
      <table>
        <tr>
          <th>name</th>
          <th>description</th>
          <th>type</th>
          <th>default</th>
        </tr>
        <tr>
          <td>id</td>
          <td>
            the assigned person ID
          </td>
          <td>path</td>
          <td></td>
        </tr>
      </table>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>*/*<br/>application/xml<br/>application/json</td>
        </tr>
      </table>
      <p>200 OK: {response: &lt;string&gt;} <br>
404 Not Found: {response: "failure", reason : &lt;string&gt;} <br>
409 Conflict: {response: "failure", reason : &lt;string&gt;} <br></p>
        <a name="path__people_canonical_-id-.html"></a>
      <h1>/people/canonical/{id}</h1>
      <p class="note">Mount Point: <a href="../people/canonical/{id}">/people/canonical/{id}</a></p>
      <a name="GETpath__people_canonical_-id-.html"></a>
      <h2>GET</h2>
      <p>
            Convenience method to get the canonical ID associated with the given id string
          </p>
      <h3>Parameters</h3>
      <table>
        <tr>
          <th>name</th>
          <th>description</th>
          <th>type</th>
          <th>default</th>
        </tr>
        <tr>
          <td>id</td>
          <td>
            the assigned person ID

Note: does not imply that a profile has been retrieved for the ID.
Not exposed via the sead-c3pr api / for internal use, e.g. by matchmaker
rightsholder rule
          </td>
          <td>path</td>
          <td></td>
        </tr>
      </table>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>text/plain</td>
        </tr>
      </table>
      <p>200 OK: canonical ID <br>
404 Not Found: {response: "failure", reason : &lt;string&gt;} <br>
409 Conflict: {response: "failure", reason : &lt;string&gt;} <br></p>
        <a name="path__people_list.html"></a>
      <h1>/people/list</h1>
      <p class="note">Mount Point: <a href="../people/list">/people/list</a></p>
      <a name="GETpath__people_list.html"></a>
      <h2>GET</h2>
      <p>
            Return the list of people as an Array
          </p>
      <h3>Response Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
          <td>(custom)</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>[ <br>
&ensp;{"@id":&lt;person_id&gt;, "email":&lt;email&gt;, "givenName" : &lt;given_name&gt;, ..., "@context" : {} },<br>
]</p>

</body>