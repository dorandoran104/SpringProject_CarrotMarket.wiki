## 📌로그인/회원가입/마이페이지
****
### 📍 로그인

* BCrypt를 통해 비밀번호 암호화
* 로그인시 전에 있었던 홈페이지 이동( request.getHeader("referer"))
* 쿠키 사용으로 로그인 유지기능
* 로그아웃시 쿠키 제거로 인해 로그인 유지기능 삭제

#### 💻 CODE
<details>
<summary>Controller</summary>

```java
//로그인 폼
	@GetMapping("/login") 
	public String loginForm(Model model,HttpServletRequest request) {
		
		String pre_Url = (String)request.getAttribute("url");
		//request.getHeader로 전 url 불러올때
		//로그인이 실패하면 전 url이 로그인폼으로 지정되어서 아래처럼 변경
		
		if(pre_Url == null) {
			model.addAttribute("url", request.getHeader("referer"));
		}else if(pre_Url.contains("member")){
			model.addAttribute("url", "/");
		}else {
			model.addAttribute("url",pre_Url);
		}
		return "member/loginForm";
	}
	
	//로그인 액션
	@PostMapping("/login")
	public String loginAction(HttpSession session, RedirectAttributes rttr,HttpServletResponse response,
			String userid, String userpwd, String url, boolean rememberMe) {
		 
		MemberVO memberVO = memberService.getMember(userid);
		if(memberVO == null) {
			rttr.addFlashAttribute("message", "일치하는 아이디가 없습니다.");
			rttr.addFlashAttribute("url",url);
			return "redirect:/member/login";
		}

		if(!BCrypt.checkpw(userpwd, memberVO.getUserpwd())) {
			rttr.addFlashAttribute("message", "비밀번호가 일치하지 않습니다.");
			rttr.addFlashAttribute("url",url);
			return "redirect:/member/login";
		}
		System.out.println(rememberMe);
		
		if (rememberMe == true) { // 로그인 유지에 체크 했을 떄
			// 쿠키등록하기
			Cookie cookie = new Cookie("userId", memberVO.getUserid());
			cookie.setMaxAge(60 * 60 * 24 * 7); // 쿠키 수명 설정 초단위
			cookie.setPath("/"); // 모든경로에 적용

			response.addCookie(cookie);
		}
		session.setAttribute("loginUser", memberVO.getId());
		session.setAttribute("username", memberVO.getUsername());
		session.setAttribute("usernickname", memberVO.getUsernickname());
		
		if(url.contains("member")) {
			url = "";
		}
		
		System.out.println("url 로그인 창 : " + url);
		return "redirect:"+ url;
	}

	//로그아웃 액션
	@GetMapping("/logoutAction")
	public String logoutAction(HttpSession session,HttpServletResponse response, HttpServletRequest request) {
		session.invalidate();
		// 쿠키 수명 0으로 만들어서 보내기
				Cookie[] cookies = request.getCookies();
				if (cookies != null) {
					for (Cookie cookie : cookies) {
						if (cookie.getName().equals("userId")) {
							cookie.setMaxAge(0);
							cookie.setPath("/ex02");
							response.addCookie(cookie);
						}
					}
				}
		String url = request.getHeader("referer");
		if(url.contains("member")) {
			return "redirect:/";
		}
		return "redirect:"+url;
	}
```
</details>

<details>
<summary>Service</summary>

```java
//로그인할때 맴버 가져오기
	@Override
	public MemberVO getMember(String userid) {
		return memberMapper.getMember(userid);
	}
```
</details>

<details>
<summary>Mapper</summary>

```html
<select id="getMember" resultType="org.ezen.ex02.domain.MemberVO">
		select * from carrot_member where userid = #{userid}
</select>
```
</details>

***
### 📍 회원가입

* 프로필 사잔 등록(AJAX)
* 아이디 중복체크(AJAX)
* 개인 or 사업자 회원 체크
* 프로필 사진은 MemberVO를 통해 DB에 정보 저장

#### 💻 CODE

<details>
<summary>Controller</summary>

```java
//회원가입 폼
	@GetMapping("/join")
	public String joinForm() {
		return "member/joinForm";
	}
	
	
	//회원가입 액션
	@PostMapping(
			value="/join",
			produces = "text/html;charset=UTF-8"
			)
	public String joinAction(MemberVO memberVO) {
		
		System.out.println(memberVO.getUuid());
		log.info("VO 확인 ::: " + memberVO);
		String hashPasswd = BCrypt.hashpw(memberVO.getUserpwd(), BCrypt.gensalt());
		memberVO.setUserpwd(hashPasswd);
		
		
		memberService.joinMember(memberVO);
		
		return "member/loginForm";
	}

	//아이디 중복 확인
	@GetMapping(
			value ="/join/{userid}",
			produces ={MediaType.TEXT_PLAIN_VALUE}
			)
	@ResponseBody
	public ResponseEntity<String> idCheck(@PathVariable("userid") String userid){
		
		MemberVO memberVO = memberService.getMember(userid);
		
		return memberVO == null ? new ResponseEntity<String>(HttpStatus.OK) : new ResponseEntity<String>(HttpStatus.INTERNAL_SERVER_ERROR);
	}

	//joinform 프로필 사진 업로드 액션
	@PostMapping(value = "/uploadAjaxAction", produces = MediaType.APPLICATION_JSON_VALUE)
	@ResponseBody
	public ResponseEntity<MemberImageDTO> uploadAjaxPost(MultipartFile uploadFile) {

	    MemberImageDTO attachDTO = new MemberImageDTO();

	    String uploadFolder = "C:/uploads";
	    String uploadFolderPath = getFolder();
	    File uploadPath = new File(uploadFolder, uploadFolderPath);

	    if (uploadPath.exists() == false) {
	        uploadPath.mkdirs();
	    }

	    String uploadFileName = uploadFile.getOriginalFilename();
	    uploadFileName = uploadFileName.substring(uploadFileName.lastIndexOf("/") + 1);

	    attachDTO.setFileName(uploadFileName);

	    UUID uuid = UUID.randomUUID();
	    uploadFileName = uuid.toString() + "_" + uploadFileName;
	    File saveFile = new File(uploadPath, uploadFileName);

	    try {
	        uploadFile.transferTo(saveFile);

	        attachDTO.setUuid(uuid.toString());
	        attachDTO.setUploadPath(uploadFolderPath);

	        if (checkImageType(saveFile)) {
	            attachDTO.setImage(true);

	            FileOutputStream thumbnail = new FileOutputStream(new File(uploadPath, "s_" + uploadFileName));
	            Thumbnailator.createThumbnail(uploadFile.getInputStream(), thumbnail, 80, 80);
	            thumbnail.close();
	        }
	    } catch (Exception e) {
	        log.error(e.getMessage());
	        return new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
	    }

	    return new ResponseEntity<>(attachDTO, HttpStatus.OK);
	}
	
	
	
	
	
	//글작성시 업로드한 이미지 미리보기 메서드
		@GetMapping(value = "/display", produces = MediaType.APPLICATION_JSON_VALUE)
		@ResponseBody
		public ResponseEntity<byte[]> getFile(String fileName) {

			// fileName은 전체 경로 보냄(YYYY/MM/DD/S_UUID/이름

			File file = new File("C:/uploads/" + fileName);


			ResponseEntity<byte[]> result = null;

			try {
				HttpHeaders header = new HttpHeaders();

				header.add("Content-Type", Files.probeContentType(file.toPath()));
				// header에 Content-Type에 MIME추가

				result = new ResponseEntity<>(FileCopyUtils.copyToByteArray(file), header, HttpStatus.OK);
				// file객체를 byte배열로 변환하여 JSON으로 반환

			} catch (IOException e) {

				e.printStackTrace();
			}
			return result;
		}
	
```
</details>

<details>
<summary>Service</summary>

```java
//회원가입
	@Override
	public void joinMember(MemberVO memberVO) {
		memberMapper.joinMember(memberVO);
	}
```
</details>

<details>
<summary>Mapper</summary>

```html
	<insert id="joinMember">
		insert into carrot_member(id, userid, userpwd, username, usernickname, useraddress, isbusiness
		
		<if test="uuid != null">
		,uuid
		</if>
		<if test="uploadPath != null">
		,uploadPath
		</if>
		<if test="fileName != null">
		,fileName
		</if>
		
		
		<if test="useremail != null">
		, useremail
		</if>
		<if test="usergender != null">
		, usergender
		</if>
		<if test="category != null">
		, category
		</if>
		)
		values(carr_mem_id_seq.nextval, #{userid},#{userpwd},#{username},#{usernickname},#{useraddress},#{isbusiness}
		
		<if test="uuid != null">
		, #{uuid}
		</if>
		<if test="uploadPath != null">
		, #{uploadPath}
		</if>
		<if test="fileName != null">
		, #{fileName}
		</if>
		
		
		<if test="useremail != null">
		, #{useremail}
		</if>
		<if test="usergender != null">
		, #{usergender}
		</if>
		<if test="category != null">
		, #{category}
		</if>
		)
	</insert>
```
</details>

***

### 📍 마이페이지

* 회원정보 변경
* 비밀번호 변경
* 회원 탈퇴

#### 💻 CODE

<details>
<summary>Controller</summary>

```java
	//내정보 폼
	@GetMapping("/myInfo")
	public String myInfo(HttpSession session, Model model) {

		int id = (int) session.getAttribute("loginUser");

		MemberVO memberVO = memberService.getMemberId(id);

		model.addAttribute("member", memberVO);

		return "member/myInfo";

	}
	
	// 내정보 수정
	@GetMapping("/modify")
	public String ModifyForm(HttpSession session, Model model) {
		int id = (int) session.getAttribute("loginUser");
		MemberVO memberVO = memberService.getMemberId(id);

		model.addAttribute("member", memberVO); // front에서 member로 VO값 불러옴

		return "member/memberModify";
	}
		
	// 내정보 수정 후 저장
		@PostMapping(
				value = "/modify",
				produces = "text/html;charset=UTF-8"
					)
		@ResponseBody
		public String modify(MemberVO memberVO){
			
			//1.비밀번호 맞는지 체크
			MemberVO dbMemberVO = memberService.getMemberId(memberVO.getId());
			if(!BCrypt.checkpw(memberVO.getUserpwd(), dbMemberVO.getUserpwd())) { //비밀번호 틀림
				return JScript.back("비밀번호가 틀렸습니다.");
			}
			//2. DB 정보 수정하기
			memberService.modifyMember(memberVO);

			return JScript.href("회원정보 수정 완료", "/ex02/member/myInfo");
		}
		//비밀번호 변경 폼
		@GetMapping("/passwd")
		public String passwdForm() {
			return "member/passwd";
		}
		
		@PostMapping(
				value = "/passwd",
				produces = "text/html;charset=UTF-8"
				)
		@ResponseBody
		public String passwd(String passwd, String newPasswd, String newPasswdConfirm, HttpSession session){
			//1. 현재 비밀번호 맞는지 체크
			int id = (int) session.getAttribute("loginUser");
			MemberVO dbMemberVO = memberService.getMemberId(id);
			
			if(!BCrypt.checkpw(passwd, dbMemberVO.getUserpwd())) { //현재 비밀번호 일치하지 않음 
				return JScript.back("현재 비밀번호가 틀렸습니다.");	
				
			}
			//2. 새 비밀번호, 새 비밀번호 확인 맞는지 체크
			if(newPasswd.equals(newPasswdConfirm) == false) { //새비밀번호, 새비밀번호 확인이 서로 다름 
				return JScript.back("새 비밀번호와 일치하지 않습니다.");	
			}
			if(newPasswd.length() <4) {
				return JScript.back("비밀번호는 4자 이상 입력해주세요");
			}

			//3. DB 비밀번호 변경
			//3-1. 비밀번호 암호화
			String hashPasswd = BCrypt.hashpw(newPasswd, BCrypt.gensalt()); 
			memberService.modifyPasswd(id, hashPasswd);			
			
			//4. 비밀번호 완료 메세지 띄우고 로그아웃처리
			return JScript.href("비밀번호 변경 완료", "/ex02/member/logoutAction");			
		}
		
		
		
		//회원탈퇴
		@GetMapping("/remove")
		public String removeForm() {
			return "member/remove";
		}
		
		@PostMapping(
				value="/remove",
				produces = "text/html;charset=UTF-8"
				)
		@ResponseBody
		public String remove(String passwd, HttpSession session){
			
			//1. 비밀번호 체크
			int id = (int) session.getAttribute("loginUser");
			MemberVO dbMemberVO = memberService.getMemberId(id);
			
			if(!BCrypt.checkpw(passwd, dbMemberVO.getUserpwd() )) { //현재 비밀번호 일치하지 않음
				return JScript.back("현재 비밀번호가 틀렸습니다.");
				
			}
			//2. DB에서 해당 아이디 정보 삭제
			memberService.deleteMemberById(id);
			
			//3. 회원탈퇴 메세지 띄우고 로그아웃 처리(세션, 쿠키 삭제)
			return JScript.href("회원탈퇴 완료", "/ex02/member/logoutAction");
		}
```
</details>

<details>
<summary>Service</summary>

```java
	//멤버 수정
	@Override
	public void modifyMember(MemberVO memberVO) {
		memberMapper.modifyMember(memberVO);
	}
	//비밀번호 수정
	@Override
	public void modifyPasswd(int id, String hashPasswd) {
		MemberVO memberVO = new MemberVO();
		memberVO.setId(id);
		memberVO.setUserpwd(hashPasswd);
		
		memberMapper.modifyPasswd(memberVO);
	}
	//회원 삭제
	@Override
	public void deleteMemberById(int id) {
		memberMapper.deleteMemberById(id);
	}
```
</details>

<details>
<summary>Mapper</summary>

```html
	<select id="getMemberId" resultType="org.ezen.ex02.domain.MemberVO">
		select * from carrot_member where id = #{id}
	</select>

	<update id="modifyMember">
		update carrot_member
		set usernickname = #{usernickname}
		, usergender = #{usergender}
		, useremail = #{useremail}
		, useraddress = #{useraddress}
		, isbusiness = #{isbusiness}
		where id = #{id}
	</update>
	
	<update id="modifyPasswd">
		update carrot_member
		set userpwd = #{userpwd}
		where id = #{id}
	</update>
	
	<delete id="deleteMemberById">
		delete from carrot_member
		where id = #{id}
	</delete>
```
</details>