[Ver completo](https://chatgpt.com/s/t_69331c1c57008191bfd29b4c48779920)

<h1><strong>📘 Estándar Oficial de Nomenclatura para Bases de Datos</strong></h1>
<h2><strong>1. Objetivo</strong></h2>
<p>Definir una convención uniforme para el nombrado de tablas, campos y estructuras relacionadas dentro de las bases de datos del sistema, garantizando consistencia, claridad, mantenibilidad y escalabilidad.</p>
<hr>
<h1><strong>2. Nomenclatura para Tablas</strong></h1>
<h2><strong>2.1 Formato general</strong></h2>
<pre><code>&lt;prefijo_módulo&gt;_&lt;entidad&gt;&lt;sufijo&gt;
</code></pre>
<h3><strong>2.2 Prefijos por módulo</strong></h3>

Módulo | Prefijo
-- | --
Administración / Configuración | adm
Recursos Humanos | rrhh
Nómina | nom
Autorizaciones | aut
Seguridad | seg
Auditoría / Logs | log
Catálogos | cat


<hr>
<h1><strong>5. Reglas Generales del Sistema</strong></h1>
<ol>
<li>
<p><strong>Consistencia absoluta</strong> en todos los módulos.</p>
</li>
<li>
<p>No usar plurales en nombres de tablas.</p>
</li>
<li>
<p>No usar abreviaturas ambiguas.</p>
</li>
<li>
<p>Evitar prefijos innecesarios como <code inline="">tbl_</code> o <code inline="">t_</code>.</p>
</li>
<li>
<p>Siempre documentar nuevas tablas siguiendo este estándar.</p>
</li>
</ol>
<hr>
