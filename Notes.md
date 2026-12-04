📝 笔记：LBS 声音地图 MVP 全栈跑通记录
🎯 一、 核心知识点复盘
今晚我成功跑通了从“本地网页前端”到“Supabase 云端数据库”的完整数据写入闭环。在这个过程中，我理解了以下核心概念：

API URL vs 数据库端点：
前端连接 Supabase 时，只需要填根 URL (https://xxx.supabase.co)，前端库会自动处理后续的路由。如果在 URL 后面多加了 /rest/v1，会导致路径重复拼接，产生 404 报错。

CDN 引用的局限性：
本地 HTML 直接通过 CDN 引入第三方库（如 supabase-js）时，如果遇到网络代理问题或 CDN 节点故障，页面不会报错，而是直接“静默死亡”（点击按钮毫无反应）。解决方案：将 JS 库文件下载到本地，用相对路径引入，彻底摆脱网络依赖。

RLS (行级安全机制) 与权限控制：
新版 Supabase 默认不自动授予 anon（匿名用户）角色操作表的权限。必须显式执行 GRANT 语句，并配置 INSERT 策略（Policy），或者直接关闭 RLS 用于本地测试。

外键约束 (Foreign Key Constraint)：
在 collects 表中，sound_id 受到 sounds 表的外键约束。如果随便传入一个不存在的 UUID，会触发 23503 错误。真实的业务逻辑中，必须先有真实存在的“声音”，才能产生收集记录。

🐛 二、 真实踩坑排错记录 (Troubleshooting)
报错现象 / 错误码	原因分析	解决方案
Uncaught SyntaxError: Identifier 'supabase' has already been declared	变量命名冲突。通过 CDN 引入的库已经在全局注册了 supabase 变量，自己声明的 const supabase 产生了覆盖冲突。	将本地声明的变量名改为 db，使用 const db = window.supabase.createClient(...)。
401 Unauthorized / 42501 permission denied	数据库权限拦截。Supabase 的 RLS 机制拦截了请求，且未给匿名用户配置 INSERT 策略。	进入 SQL Editor，执行 GRANT SELECT, INSERT ON public.collects TO anon;，并添加针对 INSERT 的 Policy。
23503 insert or update violates foreign key constraint	外键约束拦截。collects 表中传入的 sound_id 在 sounds 表中并不存在。	方案A：先在 sounds 表中插入一条测试数据（写死 UUID），再往 collects 表插入数据。方案B（测试用）：暂时删除外键约束 ALTER TABLE collects DROP CONSTRAINT collects_sound_id_fkey;。
代码刷新后全消失 / 无报错也无响应	浏览器缓存了旧版的 JS 文件，或者代码未保存直接刷新了页面。	保存文件后，必须在浏览器按 Ctrl + F5 强制刷新。并且随时按 F12 查看 Console 控制台和 Network 网络请求，捕捉“静默失败”。
💡 三、 给未来的自己的避坑建议
F12 是开发的核武器：永远不要盲猜代码为什么没反应，点开控制台，查看 Console 里的红色报错，查看 Network 里的请求状态码（401、403、404 一目了然）。

不要过度依赖 CDN：在自己本地测试或者交付项目时，尽量把核心库下载到本地，防止网络波动导致整个项目瘫痪。

理清数据流向：写代码之前，先想清楚数据是从哪里（网页输入）出发，经过哪里（API请求），最终落在哪里（数据库的哪张表）。表之间的关联（外键）决定了插入数据的先后顺序。
