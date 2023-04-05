struct UserInfo : Codable
{

    var user_email = ""
    var user_name = ""
    var user_birth = ""
    var user_gender = ""
    var user_phone = ""
    var country_code = ""
}

 do
  {

      let jsonData = try JSONEncoder().encode(userInfo)
      let jsonString = String(data: jsonData, encoding: .utf8)
  }
  catch
  {
      print("PSJ_ERROR : \(error)")
  }