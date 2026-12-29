12.29更新了新的SKILL，叫做nai5-prompt-plus,之前做的SKILL是叫做某单机游戏爱好者的NAI5 SKILL
新的SKILL 不再使用角色分区，而是使用D站的tag和自然语言进行精确描述，这种写法似乎更适合多人成人内容，！！警告，使用此SKILL会去D站核对提示词是否能用D站的短tag描述，来确保提示词写的足够简洁。所以，这会极度消耗token！！如果你不喜欢这样的写法，建议用之前的 某单机游戏爱好者的NAI5 SKILL

以下是之前做的SKILL 
本SKILL的通用构思和通用写法部分，参考了Miint-Sunny制作的https://github.com/Miint-Sunny/nai5-prompting
涉及到多人，站位相关的部分，以及漫画制作，图片反推，复杂构图的部分，由B站和PIXIV上的 某单机游戏爱好者整理制作。
如有问题，请去  https://discord.gg/hh8cHUCHCh   或者QQ群 1067312194  反馈
哦对了，我的PIXIV是https://www.pixiv.net/users/69762664   没点关注的可以点点关注

<img width="167" height="113" alt="QQ20260829-222322" src="https://github.com/user-attachments/assets/9654c8e0-8a10-4b0e-93af-0dba5d3d3b61" />

功能 ：除了基础的写提示词之外，他还能够一次性。生成带有分镜的复杂漫画提示词，以及复杂构图，反推能力
特色：这个SKILL写的提示词，除非特殊要求，否则，模型认识的版权角色不会带有眼睛，头发，衣服相关的提示词内容。

1.漫画功能：默认生成从右向左的漫画，只有当你  要求生成从左往右读的漫画时，才会生成从左往右的漫画
你不仅需要复制粘贴这些提示词，还需要依照AI给出的指令，将角色一个一个摆放到对应的位置上
例如：我要制作原神的芙宁娜，荧，胡桃枕头大战的5格漫画，其中有一格是三人同屏互动。请帮我设计剧情和分镜     
<img width="851" height="608" alt="QQ20260829-222519" src="https://github.com/user-attachments/assets/1e546888-961a-4d70-9f93-f032369eeadc" />
<img width="805" height="675" alt="QQ20260829-222525" src="https://github.com/user-attachments/assets/8164db63-9822-49fc-89de-20e13443b73a" />

<img width="589" height="865" alt="QQ20260829-223435" src="https://github.com/user-attachments/assets/e4bc4ba2-0e93-45c4-af5e-83e47a98f6ba" />


2.复杂构图：只有当你输入 复杂构图 的时候，AI才会自动帮你想一个比较复杂的构图
例如，输入“  复杂构图，小女孩在卧室玩玩具”，就能生成相对复杂的构图
<img width="1202" height="811" alt="QQ20260829-222616" src="https://github.com/user-attachments/assets/562dc86c-8357-4d8d-9b28-80be1c356b96" />

3.多人图：它能够生成多人图的提示词，并且描述这些角色的互动关系。

<img width="776" height="454" alt="QQ20260829-222658" src="https://github.com/user-attachments/assets/4e9c0577-3528-45a0-b0b6-e7fe54fe6831" />

<img width="786" height="652" alt="QQ20260829-222708" src="https://github.com/user-attachments/assets/a55e0bad-5e8e-4620-8961-ca67bd2e78bc" />

4.反推：当你上传图片，并说出反推的时候，才会反推。不仅能反推图片，还能反推漫画和多人图片。
<img width="1450" height="1198" alt="未标题-1" src="https://github.com/user-attachments/assets/d18d5e15-597c-4676-bda9-c159125892d4" />


使用方式，把  nai5-prompt-expert 这个文件夹导入一些AI的“导入skill”功能，就能用了。有些AI可能需要你把nai5-prompt-expert这个文件夹压缩之后再导入
如果你像我一样之前从来没有用过SKILL，可以问AI，如何导入和使用skill.
有的AI不支持导入SKILL，比如deepseek网页版
