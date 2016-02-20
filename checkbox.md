<!-- HTML generated using hilite.me --><div style="background: #ffffff; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><table><tr><td><pre style="margin: 0; line-height: 125%">1
2
3
4
5
6
7</pre></td><td><pre style="margin: 0; line-height: 125%">checkBox<span style="color: #333333">.</span><span style="color: #0000CC">setText</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Price&quot;</span><span style="color: #333333">);</span> <span style="color: #888888">//Текст для чекбокса</span>
            checkBox<span style="color: #333333">.</span><span style="color: #0000CC">setOnCheckedChangeListener</span><span style="color: #333333">(</span><span style="color: #008800; font-weight: bold">new</span> CompoundButton<span style="color: #333333">.</span><span style="color: #0000CC">OnCheckedChangeListener</span><span style="color: #333333">()</span> <span style="color: #333333">{</span> <span style="color: #888888">//Слушатель отметки</span>
                <span style="color: #555555; font-weight: bold">@Override</span>
                <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">onCheckedChanged</span><span style="color: #333333">(</span>CompoundButton buttonView<span style="color: #333333">,</span> <span style="color: #333399; font-weight: bold">boolean</span> isChecked<span style="color: #333333">)</span> <span style="color: #333333">{</span>
                    your_text_view<span style="color: #333333">.</span><span style="color: #0000CC">setText</span><span style="color: #333333">(</span>isChecked <span style="color: #333333">?</span> String<span style="color: #333333">.</span><span style="color: #0000CC">valueOf</span><span style="color: #333333">(</span><span style="color: #0000DD; font-weight: bold">14</span><span style="color: #333333">)</span> <span style="color: #333333">:</span> <span style="background-color: #fff0f0">&quot;&quot;</span><span style="color: #333333">);</span> <span style="color: #888888">//Если отмечен ставим в textview цифру 14, если нет - //очищаем.</span>
                <span style="color: #333333">}</span>
            <span style="color: #333333">});</span>
</pre></td></tr></table></div>
чек бокс для обработки