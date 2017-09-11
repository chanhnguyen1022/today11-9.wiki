package fjs.cs.dao.Impl;

import java.sql.SQLException;
import java.util.List;

import org.springframework.orm.hibernate3.support.HibernateDaoSupport;

import fjs.cs.action.form.CustomerForm;
import fjs.cs.action.form.EditForm;
import fjs.cs.action.form.SearchForm;
import fjs.cs.dao.CustomerDao;

public class CustomerDaoImpl extends HibernateDaoSupport implements CustomerDao{

	@Override
	public List<CustomerForm> getAllcustomers(int index) {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public int countCustomers() throws SQLException {
		// TODO Auto-generated method stub
		return 0;
	}

	@Override
	public void deleted(int i) throws SQLException {
		// TODO Auto-generated method stub
		
	}

	@Override
	public boolean EditCustomer(EditForm ef) {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public boolean addCustomer(EditForm ac) throws SQLException {
		// TODO Auto-generated method stub
		return false;
	}

	@Override
	public EditForm getEditForm(int userid) throws SQLException {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public int getPSNCDbyUsername(String customername) throws SQLException {
		// TODO Auto-generated method stub
		return 0;
	}

	@Override
	public List<CustomerForm> searchCustomers(SearchForm searchForm) {
		// TODO Auto-generated method stub
		return null;
	}

}
