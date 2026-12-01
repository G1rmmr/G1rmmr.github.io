<div id="blog-editor" hidden>
  <h1>수정</h1>
  <div class="editor-toolbar">
    <button type="button" id="write-mode" aria-controls="post-panel" aria-pressed="true">글쓰기</button>
    <button type="button" id="info-mode" aria-controls="profile-panel" aria-pressed="false">정보 변경</button>
  </div>
  <section id="profile-panel" hidden>
    <label for="bio">소개글</label>
    <textarea id="bio" rows="4" maxlength="500" disabled></textarea>
    <p>목록은 한 줄에 한 항목씩 입력하세요. 링크는 [이름](주소) 형식으로 넣을 수 있습니다.</p>
    <label for="projects">프로젝트</label>
    <textarea id="projects" rows="4" maxlength="8000" disabled></textarea>
    <label for="career">경력과 학력</label>
    <textarea id="career" rows="4" maxlength="8000" disabled></textarea>
    <label for="tools">개발 환경</label>
    <textarea id="tools" rows="4" maxlength="8000" disabled></textarea>
    <label for="activities">활동</label>
    <textarea id="activities" rows="4" maxlength="8000" disabled></textarea>
    <button type="button" id="bio-save" disabled>정보 저장</button>
    <p id="bio-status" role="status"></p>
  </section>
  <section id="post-panel" aria-label="글쓰기">
  <div class="editor-post-tools">
    <label for="post-select">편집할 글</label>
    <select id="post-select"><option value="">새 글 작성</option></select>
  </div>
  <label for="post-title">제목</label>
  <input id="post-title" type="text" maxlength="200" autocomplete="off">
  <div class="editor-columns">
    <div>
      <label for="post-body">본문</label>
      <div class="body-input">
        <pre id="body-colors" aria-hidden="true" hidden></pre>
        <textarea id="post-body" rows="20" spellcheck="false"></textarea>
      </div>
    </div>
    <details class="editor-preview" open><summary>미리보기</summary><div id="post-preview"></div></details>
  </div>
  <div class="editor-toolbar">
    <button type="button" class="editor-image-add">이미지 추가</button>
    <input id="post-images" type="file" accept="image/png,image/jpeg,image/webp,image/gif" multiple hidden>
    <button type="button" id="post-delete" hidden>삭제</button>
    <button type="button" id="post-save">임시저장</button>
    <button type="button" id="post-publish">게시</button>
  </div>
  <p id="image-status" role="status" aria-live="polite"></p>
  <p id="editor-status" role="status" aria-live="polite"></p>
  <dialog id="post-confirm" aria-labelledby="post-confirm-title">
    <h2 id="post-confirm-title">게시물 확인</h2>
    <p id="post-confirm-message"></p>
    <div class="editor-toolbar">
      <button type="button" id="post-confirm-cancel">취소</button>
      <button type="button" id="post-confirm-accept">확인</button>
    </div>
  </dialog>
  </section>
</div>

<noscript>편집창을 사용하려면 JavaScript를 활성화하세요.</noscript>
