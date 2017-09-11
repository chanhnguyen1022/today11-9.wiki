package fjs.cs.dao.Impl;

import org.springframework.orm.hibernate3.support.HibernateDaoSupport;

import fjs.cs.dao.UserDao;

public class UserDaoImpl extends HibernateDaoSupport implements UserDao {

	@Override
	public boolean authenticate(String UserId, String Password) {
		// TODO Auto-generated method stub
		return false;
	}

}
