1. DATABASE 확인
   - show databases;
2. DATABASE 생성
   - create database spring_msa; 
3. SPRING_MSA DB 사용
   - use spring_msa; 
4. 사용자 생성
   - @localhost 로 설정하면 해당 계정은 localhost DB에서만 사용가능
   - create user '${계정}'@'localhost' identified by '${비밀번호}'; 
5. 사용자 권한 부여
   - grant all privileges on spring_msa.*TO '${계정}'@'localhost'; 
   - flush privileges; 
6. 사용자 삭제
   - drop user sftth@localhost;