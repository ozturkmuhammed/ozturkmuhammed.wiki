SymmetricSecurityKey securityKey = new SymmetricSecurityKey(Encoding.ASCII.GetBytes(secretKey));


			JwtSecurityTokenHandler jwtTokenHandler= new JwtSecurityTokenHandler();
			SecurityTokenDescriptor tokenDescriptor = new SecurityTokenDescriptor
			{
				Expires = DateTime.UtcNow.AddHours(1),
				Issuer = apiKey,
				Audience = userID,
				SigningCredentials = new SigningCredentials(securityKey, SecurityAlgorithms.HmacSha256)
			};

			SecurityToken securityToken= jwtTokenHandler.CreateToken(tokenDescriptor);
			string token=jwtTokenHandler.WriteToken(securityToken);