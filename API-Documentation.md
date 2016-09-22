<body class="home">

  <div class="container">
    <header>
      <div id="header" class="column first last span-20">
        <div id="site-name" class="column span-18 append-1 prepend-1 first last"><a href="index.html">RepoServices</a></div>
        <div id="primary" class="column span-18 append-1 prepend-1 first last">
          <ul class="navigation">
            <li id="nav-rest"><a href="rest.html">REST</a></li>
            <li id="nav-data"><a href="model.html">Data Model</a></li>
            <li id="nav-downloads"><a href="downloads.html">Files and Libraries</a></li>
          </ul>
        </div>
        <div>
          <ul class="xbreadcrumbs" id="breadcrumbs">
            <li>
              <a href="index.html" class="home">Home</a> &gt;
            </li>
            <li>
              <a href="rest.html">REST</a> &gt;
              <ul>
                <li><a href="model.html">Data Model</a></li>
                <li><a href="rest.html">REST</a></li>
                <li><a href="downloads.html">Files and Libraries</a></li>
              </ul>
            </li>
            <li class="current">
              <a href="resource_RepoServices.html">RepoServices</a>
              <ul>
                <li><a href="resource_PeopleServices.html">PeopleServices</a></li>
                <li><a href="resource_RepoServices.html">RepoServices</a></li>
                <li><a href="resource_ROServices.html">ROServices</a></li>
                <li><a href="resource_SearchService.html">SearchService</a></li>
              </ul>
            </li>
          </ul>
        </div>
      </div>
    </header>
    <div id="main" class="column first last span-20">
      <h1>RepoServices</h1>
      <h1>/repositories</h1>
      <p class="note">Mount Point: <a href="../repositories">/repositories</a></p>
      <a name="POSTpath__repositories.html"></a>
      <h2>POST</h2>
      <p>
            Register a new Repository
          </p>
      <h3>Request Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
            <td>profileString</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>profileString is a json profile document for the new repository.<br></p>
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
      <p>201: {orgidentifier: &lt;repository_identifier&gt;} <br>
400 Bad Request: {response: "Failure", reason : &lt;string&gt;} <br>
409 Conflict: {response: "Failure", reason : &lt;string&gt;}</p>
      <a name="GETpath__repositories.html"></a>
      <h2>GET</h2>
      <p>
            Return the list of repositories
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
      <p>[<br>
&ensp;{<br>
&ensp;&ensp;"orgidentifier":&lt;repository_id&gt;,<br>
&ensp;&ensp;"repositoryUrl":&lt;repository_url&gt;,<br>
&ensp;&ensp;"repositoryName":&lt;repo_name&gt;,<br>
&ensp;&ensp;"lastUpdate":&lt;profile update date&gt;<br>
&ensp;}<br>
]</p>
        <a name="path__repositories_-id-.html"></a>
      <h1>/repositories/{id}</h1>
      <p class="note">Mount Point: <a href="../repositories/{id}">/repositories/{id}</a></p>
      <p>
        The following operations are supported on this resource:
      </p>
      <ul>
        <li><a href="#GETpath__repositories_-id-.html">GET</a></li>
        <li><a href="#PUTpath__repositories_-id-.html">PUT</a></li>
        <li><a href="#DELETEpath__repositories_-id-.html">DELETE</a></li>
      </ul>
      <a name="GETpath__repositories_-id-.html"></a>
      <h2>GET</h2>
      <p>
            Return the profile for a given repository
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
            the assigned repository ID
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
      <p>200 OK: {"orgidentifier":&lt;repository_id&gt;, "repositoryUrl":&lt;repository_url&gt;,... } <br>
404 Not Found: {failure : &lt;string&gt;} <br></p>
      <a name="PUTpath__repositories_-id-.html"></a>
      <h2>PUT</h2>
      <p>
            Update the profile for a given repository. The orgidentifier element in the new profile must exist and must match the {id} being PUT.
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
            the assigned repository ID
          </td>
          <td>path</td>
          <td></td>
        </tr>
      </table>
      <h3>Request Body</h3>
      <table>
        <tr>
          <td align="right">element:</td>
            <td>profile</td>
        </tr>
        <tr>
          <td align="right">media types:</td>
          <td>application/json</td>
        </tr>
      </table>
      <p>(no documentation provided)</p>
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
      <p>200 OK: {response : &lt;string&gt;} <br>
404 Not Found: {failure : &lt;string&gt;} <br></p>
      <a name="DELETEpath__repositories_-id-.html"></a>
      <h2>DELETE</h2>
      <p>
            Unregister a repository and remove its profile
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
            the assigned repository ID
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
      <p>200 OK: {response : &lt;string&gt;} <br>
404 Not Found: {failure : &lt;string&gt;} <br></p>
        <a name="path__repositories_-id-_researchobjects.html"></a>
      <h1>/repositories/{id}/researchobjects</h1>
      <p class="note">Mount Point: <a href="../repositories/{id}/researchobjects">/repositories/{id}/researchobjects</a></p>
      <a name="GETpath__repositories_-id-_researchobjects.html"></a>
      <h2>GET</h2>
      <p>
            Return the set of ROs for a given repository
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
            (no documentation provided)
          </td>
          <td>path</td>
          <td></td>
        </tr>
        <tr>
          <td>Purpose</td>
          <td>
            filter by the purpose flag of the research object; the values for the 'purpose' can be 'Production' or 'Testing-Only'
          </td>
          <td>query</td>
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
      <p>An array of JSON objects that include the Identifier and Title of the Aggregation, the Repository id, and the list of Status messages</p>
        <a name="path__repositories_-id-_researchobjects_new.html"></a>
      <h1>/repositories/{id}/researchobjects/new</h1>
      <p class="note">Mount Point: <a href="../repositories/{id}/researchobjects/new">/repositories/{id}/researchobjects/new</a></p>
      <a name="GETpath__repositories_-id-_researchobjects_new.html"></a>
      <h2>GET</h2>
      <p>
            Return the set of new ROs for a given repository (those that have no status messages from the repository
associated with them).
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
            (no documentation provided)
          </td>
          <td>path</td>
          <td></td>
        </tr>
        <tr>
          <td>Purpose</td>
          <td>
            filter by the purpose flag of the research object; the values for the 'purpose' can be 'Production' or 'Testing-Only'
          </td>
          <td>query</td>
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
      <p>An array of JSON objects that include the Identifier and Title of the Aggregation, the Repository id,
and the list of Status messages (e.g. those from sead-cpr itself)</p>

  </div>

</body>
