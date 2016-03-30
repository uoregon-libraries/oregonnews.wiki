to add an essay where the filename is auroraborealis.html  
1. check over html, template tags  
2. move into oregon/templates/history/ and if needed, fix permissions  
3. add links in oregon/templates/history/essays_or.html, eg  
&lt;li&gt;&lt;a href="{% url chronam_auroraborealis %}"&gt;Aurora, &lt;em&gt;Aurora Borealis&lt;/em&gt; Essay&lt;/a&gt;&lt;/li&gt;  
4. add item to the end of oregon/views/static.py, eg  
@cache_page(settings.DEFAULT_TTL_SECONDS)  
def auroraborealis(request):  
    page_title = "Aurora Borealis"  
    return render_to_response('history/auroraborealis.html', dictionary=locals(),  
                              context_instance=RequestContext(request))  
5. add item to the static import list in oregon/views/__init__.py  
6. add item to urls.py, eg  
url(r'^history/auroraborealis/$','auroraborealis', name="chronam_auroraborealis"),  
7. be ready to restart  
sudo service jetty restart  
sudo service httpd restart  