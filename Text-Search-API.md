<h2>Text Search API</h2>

<h3>Currently Supported</h3>

<p>/search/users/:id</p>

<ul>
<li>User Name (First and Last)</li>
<li>User Email</li>
<li>User id (user_name)</li>
</ul>

<pre><code class="JSON response">    
{
    &quot;search_results&quot;: [
        {
            &quot;active&quot;: true, 
            &quot;email&quot;: &quot;FirstLast@somedomain.com&quot;, 
            &quot;first_name&quot;: &quot;First&quot;, 
            &quot;id&quot;: 1, 
            &quot;last_name&quot;: null, 
            &quot;organization&quot;: &quot;ASA&quot;, 
            &quot;organization_id&quot;: 1, 
            &quot;phone_alternate&quot;: null, 
            &quot;phone_primary&quot;: null, 
            &quot;role&quot;: null, 
            &quot;scopes&quot;: [
                &quot;user_admin&quot;
            ], 
            &quot;user_id&quot;: &quot;admin&quot;, 
            &quot;user_name&quot;: &quot;admin&quot;
        }
    ]
}
</code></pre>

<p>/search/platform_deployments/display_name/:id</p>

<ul>
<li>Platform display name, partial search or full.</li>
</ul>

<pre><code class="JSON Response">{
    &quot;search_results&quot;: [
        {
            &quot;array_id&quot;: 1, 
            &quot;display_name&quot;: &quot;Coastal Endurance OR Offshore Hybrid Profiler Mooring - Profiler&quot;, 
            &quot;end_date&quot;: null, 
            &quot;geo_location&quot;: {
                &quot;coordinates&quot;: [
                    -124.95, 
                    44.37
                ], 
                &quot;type&quot;: &quot;Point&quot;
            }, 
            &quot;id&quot;: 24, 
            &quot;reference_designator&quot;: &quot;CE04OSHY-DP01B&quot;, 
            &quot;start_date&quot;: null
        }
     ]
  }
</code></pre>

<p>/search/organization/organization_name/:id</p>

<ul>
<li>Organization name</li>
</ul>

<pre><code class="JSON response">{
    &quot;search_results&quot;: [
        {
            &quot;id&quot;: 1, 
            &quot;organization_name&quot;: &quot;ASA&quot;
        }
    ]
}
</code></pre>