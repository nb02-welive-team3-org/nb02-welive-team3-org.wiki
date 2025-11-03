## 📌 개요
공지사항은 아파트 입주민들한테 다양한 공지사항에 대해 알려주는 기능을 제공합니다.

### 기술 스택
* Backend: Node.js + TypeScript + Express
* Database: TypeORM + PostgreSQL
* Validation: Zod
* Style: 함수형 프로그래밍
* Test: Jest + Supertest

<html>
<body>
<!--StartFragment--><h1 data-start="66" data-end="83">📂 API 엔드포인트 목록</h1>
<img width="1176" height="467" alt="image" src="https://github.com/user-attachments/assets/2417a152-c83c-45b0-8abf-464f2009e279" />

<html>
<body>
<!--StartFragment--><h2 data-start="957" data-end="990">▶️ 공지 생성 — <code data-start="971" data-end="990">POST /api/notices</code></h2>
<h3 data-start="992" data-end="1026">Request Body (CreateNoticeDto)</h3>
<pre class="overflow-visible!" data-start="1027" data-end="1224"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"제목"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"content"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"본문"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"boardId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"보드 UUID"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"isPinned"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"startDate"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-01T00:00:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"endDate"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-10T00:00:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"category"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"COMMUNITY"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<blockquote data-start="1225" data-end="1258">
<p data-start="1227" data-end="1258"><code data-start="1227" data-end="1235">userId</code>는 서버에서 <strong data-start="1242" data-end="1249">JWT</strong>로 추출해 사용.</p>
</blockquote>
<h3 data-start="1260" data-end="1278">Response (201)</h3>
<pre class="overflow-visible!" data-start="1279" data-end="1324"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"정상적으로 등록 처리되었습니다"</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1326" data-end="1329">
<h2 data-start="1331" data-end="1366">📜 공지 목록 조회 — <code data-start="1348" data-end="1366">GET /api/notices</code></h2>
<h3 data-start="1368" data-end="1384">Query Params</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
<img width="1010" height="307" alt="image" src="https://github.com/user-attachments/assets/ccb5c9f5-0642-4230-ad8f-f01284cea96b" />


</div></div>
<h3 data-start="1767" data-end="1785">Response (200)</h3>
<pre class="overflow-visible!" data-start="1786" data-end="2178"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"notices"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"noticeId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"category"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"MAINTENANCE"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"엘리베이터 점검 안내"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"writerName"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리사무소"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"boardId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"viewsCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"commentsCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">3</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"isPinned"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"createdAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-06T08:30:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"updatedAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-08T08:30:00Z"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"totalCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">42</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2180" data-end="2183">
<h2 data-start="2185" data-end="2231">🔎 공지 상세 조회 — <code data-start="2202" data-end="2231">GET /api/notices/{noticeId}</code></h2>
<h3 data-start="2233" data-end="2241">Path</h3>
<ul data-start="2242" data-end="2271">
<li data-start="2242" data-end="2271">
<p data-start="2244" data-end="2271"><code data-start="2244" data-end="2254">noticeId</code> (UUID, required)</p>
</li>
</ul>
<h3 data-start="2273" data-end="2291">Response (200)</h3>
<pre class="overflow-visible!" data-start="2292" data-end="2807"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"noticeId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"category"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"MAINTENANCE"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"엘리베이터 점검 안내"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"content"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"…본문…"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"boardId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"writerName"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"관리사무소"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"isPinned"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"viewsCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"commentsCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">3</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"comments"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"commentId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"content"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"확인했습니다."</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"createdAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-07T12:11:44Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"updatedAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-07T12:19:08Z"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"createdAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-06T08:30:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"updatedAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-08T08:30:00Z"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2809" data-end="2812">
<h2 data-start="2814" data-end="2859">✏️ 공지 수정 — <code data-start="2828" data-end="2859">PATCH /api/notices/{noticeId}</code></h2>
<h3 data-start="2861" data-end="2869">Path</h3>
<ul data-start="2870" data-end="2899">
<li data-start="2870" data-end="2899">
<p data-start="2872" data-end="2899"><code data-start="2872" data-end="2882">noticeId</code> (UUID, required)</p>
</li>
</ul>
<h3 data-start="2901" data-end="2930">Request Body (부분 업데이트 허용)</h3>
<pre class="overflow-visible!" data-start="2931" data-end="3136"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"category"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"MAINTENANCE"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"수정된 제목"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"content"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"수정된 본문"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"boardId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"isPinned"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">false</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"startDate"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-01T00:00:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"endDate"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-10T00:00:00Z"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3138" data-end="3156">Response (200)</h3>
<pre class="overflow-visible!" data-start="3157" data-end="3404"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"noticeId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"userId"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"uuid"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"category"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"MAINTENANCE"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"title"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"수정된 제목"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"isPinned"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">false</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"viewsCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">25</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"commentsCount"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">3</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"createdAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-06T08:30:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"updatedAt"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-06-08T08:30:00Z"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3406" data-end="3409">
<h2 data-start="3411" data-end="3458">🗑️ 공지 삭제 — <code data-start="3426" data-end="3458">DELETE /api/notices/{noticeId}</code></h2>
<h3 data-start="3460" data-end="3468">Path</h3>
<ul data-start="3469" data-end="3498">
<li data-start="3469" data-end="3498">
<p data-start="3471" data-end="3498"><code data-start="3471" data-end="3481">noticeId</code> (UUID, required)</p>
</li>
</ul>
<h3 data-start="3500" data-end="3518">Response (200)</h3>
<pre class="overflow-visible!" data-start="3519" data-end="3564"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"정상적으로 삭제 처리되었습니다"</span></span><span> </span><span><span class="hljs-punctuation">}</span></span></span></code></div></div></pre><!--EndFragment-->
</body>
</html>

## 공지사항 API 데스트 

### 공지사항 생성 
<img width="906" height="427" alt="공지사항 등록 2025-11-03 112532" src="https://github.com/user-attachments/assets/244af41c-08e9-481a-82e0-6d805423f071" />

### 공지사항 조회 
<img width="902" height="920" alt="공지사항 목록 조회 1 2025-11-03 112646" src="https://github.com/user-attachments/assets/06bd79cb-25d9-447e-9de4-3a4c27b62d57" />
<img width="908" height="925" alt="공지 사항 목록 조회 2 2025-11-03 112731" src="https://github.com/user-attachments/assets/dc18a052-a948-4833-a901-2b2be8d437f1" />

### 공지사항 상세 조회 
<img width="792" height="777" alt="공지사항 상세 조회  2025-11-03 141400" src="https://github.com/user-attachments/assets/809a2518-a455-4ff9-86f9-0b7d9e7b778a" />


### 공지사항 수정 
<img width="788" height="475" alt="공지사항 수정  2025-11-03 134427" src="https://github.com/user-attachments/assets/49d7e844-202c-4afe-87b6-e9369f001b25" />

### 공지사항 삭제 
<img width="756" height="502" alt="공지사항 삭제  2025-11-03 134535" src="https://github.com/user-attachments/assets/53123634-cb7b-4a63-949e-a38712c55639" />

