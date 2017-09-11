package fjs.cs.bo;

import fjs.cs.model.User;

public interface UserBo {
	public boolean authenticate(String UserId, String Password);
}
